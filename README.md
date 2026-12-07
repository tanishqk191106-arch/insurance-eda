# Medical Insurance Cost Analysis

## Question
Which factors drive higher medical insurance charges?

## Data
Kaggle medical insurance dataset: https://www.kaggle.com/datasets/rahulvyasm/medical-insurance-cost-prediction

7 columns: age, sex, bmi, children, smoker, region, charges.

## Method
- Removed duplicates (2,772 rows reduced to 1,337); there were no missing values
- Checked outliers with box plots and kept them
- Used groupby, correlation and charts to explore the data
- Tools: Python, pandas, Matplotlib, Google Colab

## Key findings
1. 1,435 of 2,772 rows (about 52%) were duplicates; 1,337 rows remained after removing them
2. Smokers (274, about 20%) average 32,050 in charges vs 8,441 for non-smokers (about 3.8x)
3. Among smokers, those with BMI above 30 average 41,693 vs 21,369 for BMI 30 or below. For non-smokers the gap is small (8,866 vs 7,967)
4. 130 of the 133 charges above 35,000 belong to smokers (98%)
5. Age (0.30) and BMI (0.20) are positively correlated with charges; children (0.07) barely matters
6. Southeast has the highest average charges (14,735) and the highest share of smokers (25%)

## Recommendation
Smoking status is the biggest factor in premiums. Smoking combined with high BMI is the most expensive group.

## Limitations
- The data shows association, not causation
- The dataset is small (1,337 rows) and has no income or health history
- The BMI 30 cut-off was my own choice

## How to run
Open insurance_eda.ipynb in Google Colab, upload the CSV from Kaggle and run the cells.
