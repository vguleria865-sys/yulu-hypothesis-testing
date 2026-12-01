# yulu-hypothesis-testing
Exploratory Data Analysis and Hypothesis Testing on Yulu Bike Rentals
# Yulu Bike Sharing – Exploratory Data Analysis & Hypothesis Testing

## Project Overview

This project focuses on analysing bike-sharing rental data to understand the factors that influence rental demand.

Yulu wants to understand how variables such as season, weather and working days affect the demand for shared electric vehicles.

The objective is to explore the data, perform statistical hypothesis testing and derive actionable business insights.

## Business Objectives

- Understand bike rental demand across different seasons.
- Analyse the impact of weather conditions on rental demand.
- Compare rentals on working days and non-working days.
- Identify relationships between weather and season.
- Provide data-driven business recommendations.

## Dataset

The dataset contains historical bike-sharing rental information from 2011–2012.

Key columns include:

- `datetime`: Date and time of rental
- `season`: Season category
- `holiday`: Whether the day is a holiday
- `workingday`: Whether the day is a working day
- `weather`: Weather category
- `temp`: Temperature
- `humidity`: Humidity level
- `windspeed`: Wind speed
- `casual`: Casual user rentals
- `registered`: Registered user rentals
- `count`: Total bike rentals

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Analysis Performed

### 1. Exploratory Data Analysis (EDA)
- Dataset structure and data types
- Missing value analysis
- Descriptive statistics
- Univariate and bivariate analysis
- Outlier detection using IQR
- Correlation analysis
- Visualisation of rental patterns

### 2. Hypothesis Testing

| Business Question | Statistical Test |
|---|---|
| Working day vs non-working day rentals | Welch's Independent T-test |
| Seasonal differences in rental demand | Welch ANOVA |
| Weather differences in rental demand | Welch ANOVA |
| Association between weather and season | Chi-Square Test |

Significance level: 0.05

## Key Findings

1. **Working Days:** No statistically significant difference was found in average rentals between working and non-working days (p-value ≈ 0.2164).

2. **Seasonal Demand:** Rental demand differs significantly across seasons. Fall recorded the highest average demand in this dataset.

3. **Weather Impact:** Rental demand differs significantly across weather categories 1, 2 and 3. Clear weather recorded the highest average demand.

4. **Weather and Season:** A statistically significant association was found between weather and season. The association strength was small.

## Business Recommendations

- Increase bike availability during high-demand seasons.
- Monitor weather forecasts to plan fleet availability.
- Analyse peak hours separately before making working-day fleet allocation decisions.
- Use seasonal and weather information as potential features for demand forecasting.

## Repository Structure

```text
yulu-hypothesis-testing/
│
├── README.md
├── notebooks_Yulu_Bike_Sharing_Final_Executed (1).ipynb
└── bike_sharing.txt
```

## Important Dataset Limitation

The dataset represents historical bike-sharing activity from 2011–2012, with holiday and working-day definitions referring to Washington, DC. These findings should not be treated as direct evidence of current Yulu operations in India. Current, location-specific data would be needed to validate the recommendations.

## Conclusion

This project demonstrates the application of Python, exploratory data analysis and statistical hypothesis testing to understand bike rental demand and derive business insights.
