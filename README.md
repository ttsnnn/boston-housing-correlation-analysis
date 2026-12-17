# Correlation Analysis of the Boston Housing Dataset

## Overview

This project investigates relationships between numerical features of the Boston Housing dataset using exploratory data analysis and statistical correlation methods.

The analysis includes pairwise scatter plots, normality testing, Spearman's rank correlation, statistical significance filtering, and correlation heatmap visualization.

The goal is to identify meaningful relationships between variables, examine their strength and direction, and detect groups of strongly correlated features.

## Technologies

- Python
- Pandas
- SciPy
- Matplotlib
- Seaborn

## Features

- Loading and preprocessing the Boston Housing dataset.
- Removing the categorical `CHAS` variable before numerical correlation analysis.
- Visualizing pairwise relationships using scatter plot matrices.
- Testing feature distributions for normality using the Shapiro–Wilk test.
- Generating normal probability (Q-Q) plots.
- Calculating Spearman's rank correlation coefficients.
- Filtering statistically insignificant correlations using a significance level of 0.05.
- Visualizing the resulting correlation matrix as a heatmap.
- Identifying groups of strongly correlated features.

## Dataset

The project uses the **Boston Housing dataset**, containing 506 observations and 14 original variables describing housing characteristics and socioeconomic indicators in Boston-area neighborhoods.

The `CHAS` variable is excluded from the correlation analysis because it is categorical and binary. The remaining 13 numerical features are used.

## Analysis

### 1. Pairwise Relationship Visualization

A pairplot is generated to examine relationships between all pairs of numerical features.

The visual analysis focuses on:
- Linear and non-linear relationships.
- Monotonic associations.
- Pairs of features with no apparent relationship.
- Potential outliers.
- Possible heterogeneity in the data.

### 2. Normality Testing

The Shapiro–Wilk test is applied to every numerical feature.

Normal probability plots (Q-Q plots) are also generated to visually assess deviations from normality.

The significance level is set to 0.05.

### 3. Correlation Analysis

Since the Shapiro–Wilk tests indicate that none of the numerical features follow a normal distribution, Spearman's rank correlation coefficient is selected.

Unlike Pearson's correlation, Spearman's method measures monotonic relationships using ranked observations and does not require normally distributed variables.

### 4. Statistical Significance Filtering

Each pairwise Spearman correlation is tested at a significance level of:

`α = 0.05`

Coefficients with p-values greater than 0.05 are replaced with zero in the resulting matrix.

This makes it easier to distinguish statistically significant associations from insignificant ones.

### 5. Correlation Heatmap

The filtered correlation matrix is visualized using a heatmap with a color scale ranging from -1 to 1.

The visualization highlights the direction and strength of statistically significant relationships between features.

## Results and Observations

### Strong Positive Correlations

The strongest positive associations identified include:

- `CRIM` and `NOX` — 0.82.
- `NOX` and `AGE` — 0.80.
- `NOX` and `INDUS` — 0.79.

These relationships indicate that certain housing and neighborhood characteristics tend to increase together.

### Strong Negative Correlations

The strongest negative associations include:

- `NOX` and `DIS` — -0.88.
- `DIS` and `AGE` — -0.80.
- `MEDV` and `LSTAT` — -0.85.

These relationships indicate that higher values of one feature tend to correspond to lower values of another.

### Groups of Correlated Features

The analysis identifies several groups of related variables:

- `CRIM`, `INDUS`, `NOX`, and `AGE` demonstrate strong positive associations with one another.
- Features such as `ZN`, `DIS`, `BLACK`, `RM`, and `MEDV` show negative associations with several features in the first group.

These patterns suggest that some variables contain overlapping information and may be related to common underlying characteristics of the neighborhoods.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/ttsnnn/boston-housing-correlation-analysis.git
cd boston-housing-correlation-analysis
```

### 2. Install dependencies

```bash
pip install pandas numpy scipy matplotlib seaborn
```

### 3. Prepare the dataset

Place `Boston.csv` in the `data/` directory and update the file path in the notebook if necessary.

### 4. Run the notebook

Open the Jupyter Notebook and execute the cells sequentially.

## Academic Context

This project was completed as a university laboratory assignment.

**Author:** Tetiana Matviichuk

**Topic:** Correlation Analysis

**Objective:** To investigate relationships between numerical variables, assess distribution normality, calculate statistically significant correlation coefficients, and identify groups of strongly correlated features.
