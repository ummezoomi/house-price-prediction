# House Price Prediction

Regression models that predict median house value in California districts (1990 census).

## Workflow
Data inspection, 80/20 split (random_state=42), EDA on training data,
outlier clipping, imputation, scaling, model comparison with 5-fold cross-validation.

## Results (errors in units of $100,000)
| Model | CV RMSE | Test MAE | Test RMSE | Test R2 |
|---|---|---|---|---|
| Gradient Boosting | 0.464 | 0.295 | 0.448 | 0.847 |
| Random Forest | 0.511 | 0.327 | 0.506 | 0.805 |
| Linear Regression | 0.669 | 0.498 | 0.680 | 0.647 |

**Best model:** Gradient Boosting

## Limitations
Old (1990) data, target capped at about $500,000, and district-level rather than single-house prices.

## How to run
    pip install -r requirements.txt
    jupyter notebook house_price_prediction.ipynb
