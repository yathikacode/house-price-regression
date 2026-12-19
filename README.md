# House Price Prediction (Pune)

## Dataset
Synthetic Pune flat sales: 3,200 flats in 16 localities, with size, bedrooms (bhk), bathrooms, floor, building age, furnishing, parking, gated society, metro within 1 km, and distance to the IT park. The target is the flat price in **lakh rupees**. There were no missing values and no duplicate rows. I used this dataset, not the California housing data.

## Approach
- Dropped `house_id` (just an ID) and one-hot encoded the text columns (locality, furnishing, etc.), giving 27 features.
- 80/20 train/test split (2,560 train, 640 test, random_state = 42).
- Baseline: always predicts the average training price (89.32 lakh).
- Trained Linear Regression and a Random Forest (300 trees).
- Compared models with 5-fold cross-validation on the training set only. The test set was used once, at the end, for the final scores.

## Model comparison (test set)
| Model | MAE (lakh) | RMSE (lakh) | R2 |
|---|---|---|---|
| Baseline (mean) | 33.93 | 43.74 | -0.000 |
| Linear Regression | 9.34 | 12.91 | 0.913 |
| Random Forest | **7.15** | **9.71** | **0.951** |

Random Forest is the best model. It is wrong by about 7 lakh on average, against about 34 lakh for the baseline.

## Cross-validation (training set)
| Model | CV MAE | CV RMSE | CV R2 |
|---|---|---|---|
| Baseline (mean) | 34.44 | 45.12 | -0.005 |
| Linear Regression | 9.23 | 12.95 | 0.917 |
| Random Forest | 7.94 | 11.89 | 0.930 |

Cross-validation scores are close to the test scores, so the models are not overfitting.

## Feature importance
The Random Forest relies mostly on flat size.

| Feature | Importance |
|---|---|
| area_sqft | 0.607 |
| km_to_it_park | 0.098 |
| metro_within_1km (Yes) | 0.080 |
| age_years | 0.031 |
| locality: Hinjewadi | 0.027 |
| locality: Koregaon Park | 0.025 |

Size explains about 61% of the model's decisions. Distance to the IT park and being near a metro come next, then the age of the building. Individual localities matter much less on their own.

## Where the model makes its biggest errors
The model is least accurate for **large and expensive flats**. The average error is about 15.8 lakh for flats above 1,800 sqft, against about 4.9 lakh for flats under 700 sqft, and 14.1 lakh for flats priced above 150 lakh, against 4.5 lakh for those under 50 lakh.

Likely reasons:
- **Few examples.** Only 42 test flats are above 1,800 sqft and 63 above 150 lakh, so the model has less to learn from at the top end.
- **Trees cannot extrapolate.** A Random Forest predicts an average of flats it has seen, so very expensive flats are pulled towards the middle.
- **Errors grow with price.** A 10% mistake on a 200 lakh flat is 20 lakh, but only 5 lakh on a 50 lakh flat.
- **Premium localities.** Koregaon Park (12.7 lakh) and Shivajinagar (12.1 lakh) have the largest errors, as prices there depend on things the data does not have (exact building, view, builder).
- **Individual outliers.** The worst single errors (about 30 to 34 lakh) are flats whose price does not match their size and locality, for example a 1,009 sqft Koregaon Park flat sold for 165 lakh, where the model predicted 131 lakh.

## What MAE and RMSE mean
Both are measured in the dataset's unit, **lakh rupees** (1 lakh = 100,000 rupees).

- **MAE (mean absolute error):** the average size of the mistake. The Random Forest MAE of 7.15 means its predictions are off by about 7.15 lakh rupees on average.
- **RMSE (root mean squared error):** also in lakh rupees, but it punishes big mistakes more. The Random Forest RMSE of 9.71 lakh is higher than its MAE, which tells us a few flats have much larger errors than the rest.
- **R2:** the share of price variation the model explains. 0.951 means about 95%; the baseline's 0 means it explains nothing.
