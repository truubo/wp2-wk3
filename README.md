# King County Housing Data Cleaning

## Dataset and Challenges
This project uses the King County, WA house sales dataset (`kc_house_data.csv`) with fields such as `price`, `bedrooms`, `bathrooms`, `sqft_living`, and `date`.
The main challenges are handling missing values, normalizing date/text formatting, and identifying extreme price outliers that can skew analysis.

## Missing-Value Strategy
- Numeric columns are imputed with the median to reduce sensitivity to outliers.
- Rows missing `price` are removed because `price` is the target variable.

## Outlier Detection and Outcome
Outliers are detected using the IQR method on `price` (values below Q1 - 1.5 * IQR or above Q3 + 1.5 * IQR).
The notebook visualizes these with a box plot and histogram, then removes outliers to create a cleaned dataset for analysis.

## How to Run
1. Open `main.ipynb` in Jupyter or VS Code.
2. Run all cells from top to bottom.