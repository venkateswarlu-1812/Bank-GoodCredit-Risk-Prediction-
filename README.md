# Bank GoodCredit – Credit Risk Prediction

## Project Overview

An end-to-end machine learning project designed to assess customer credit risk and classify customers based on their credit history, repayment behaviour and financial activity.

The project uses LightGBM and XGBoost ensemble learning to achieve a test Gini score of 38.61%, exceeding the reference benchmark of 37.90%.

## Dataset Overview

- Customer Account Data: 186,329 records
- Customer Enquiry Data: 413,188 records
- Customer Demographics Data: 23,896 records
- Total Unique Customers: 23,896

## Project Workflow

1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Data Leakage Prevention
5. Gain-Based Feature Selection
6. LightGBM and XGBoost Model Training
7. Ensemble Learning
8. Probability Calibration
9. Model Evaluation and Decile Rank Ordering

## Model Performance

| Metric | Result |
|---|---:|
| Test Gini | 38.61% |
| Reference Gini | 37.90% |
| ROC-AUC | 0.6931 |
| Stratified CV Gini | 38.71% |
| KS Statistic | 0.3032 |
| Selected Features | 150 |
| Test Customers | 7,180 |

## Key Features

- Multi-source banking data integration
- Credit utilisation and repayment analysis
- Payment history and delinquency feature engineering
- Time-based cross-validation
- Gain-based feature selection
- Ensemble-based credit risk prediction
- Customer risk scoring and decile analysis

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- XGBoost
- Matplotlib
- Joblib
- Google Colab

## Business Impact

The model demonstrates how machine learning can support
credit risk assessment by identifying higher-risk customers
and generating interpretable risk-ranking reports.

## Limitations

The reported benchmark improvement is a retrospective
point estimate, conditional on confirming anonymised
feature availability. Further independent validation
is required before production deployment.

## Data Privacy

Confidential client datasets, customer information and
sensitive model outputs are not publicly distributed.

## Conclusion

The project successfully demonstrates an end-to-end
credit risk modelling pipeline, integrating data analytics,
feature engineering, ensemble learning and business-oriented
model evaluation.
