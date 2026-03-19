# K-Means Clustering for Country Development Analysis

This project applies **K-Means clustering** to group countries based on socio-economic and health indicators. The goal is to support **HELP International** in deciding how to allocate a **$100 million aid budget** by identifying countries and clusters with the greatest development need.

## Project Objective

The notebook explores whether countries can be grouped into meaningful development categories using unsupervised learning. After clustering, the project interprets the resulting groups and proposes a funding strategy for the highest-need clusters.

## Dataset

The dataset contains **167 countries** and **10 columns**:

- `country`: Country name
- `child_mort`: Child mortality rate
- `exports`: Exports as a percentage of GDP
- `health`: Health spending as a percentage of GDP
- `imports`: Imports as a percentage of GDP
- `income`: Net income per person
- `inflation`: Inflation rate
- `life_expec`: Life expectancy
- `total_fer`: Total fertility rate
- `gdpp`: GDP per capita

## Data Quality and Cleaning

The notebook includes an initial inspection of the dataset before clustering:

- Checked data types using `info()`
- Verified summary statistics using `describe()`
- Checked for missing values
- Checked for duplicate rows
- Converted numeric columns when needed

### Cleaning Summary

- Total rows: **167**
- Missing values: **0**
- Duplicate rows: **0**

This means the dataset was already clean and suitable for clustering after validation.

## Exploratory Data Analysis

Several visualizations are used to understand the data before modeling:

- Correlation heatmap
- Pairplot of numeric variables
- Cluster scatter plot
- Cluster size histogram

### Key Observations

- `income` and `gdpp` are strongly positively related
- `child_mort` is negatively related to `life_expec`
- Countries with low GDP per capita often show higher fertility and child mortality
- The variables clearly represent different dimensions of development and are suitable for clustering

## Feature Scaling

Because K-Means is distance-based, all numeric features were standardized using `StandardScaler` before training.

## Model

The notebook uses **K-Means clustering** from scikit-learn.

### Model Selection

Different values of **k** from **2 to 10** were tested using the **silhouette score**.

Silhouette scores reported in the notebook:

- k = 2 → 0.2874
- k = 3 → 0.2833
- k = 4 → 0.2960
- k = 5 → 0.2993
- k = 6 → 0.2287
- k = 7 → 0.2477
- k = 8 → 0.2388
- k = 9 → 0.2073
- k = 10 → 0.2022

The final choice was:

- **Selected k = 5**
- Reason: it gave the **best silhouette score** while still producing interpretable development groups

## Cluster Interpretation

After fitting the final K-Means model with **5 clusters**, each country was assigned a cluster label and the average profile of each cluster was analyzed.

### Cluster-Level Profile Highlights

- **Cluster 1**: High child mortality, low income, low GDP per capita, low life expectancy  
  → Represents **high-need developing countries**
- **Cluster 4**: Extreme case with very high inflation, very high child mortality, low GDP per capita  
  → Represents a **very urgent special-case cluster**
- **Cluster 3**: High income, high life expectancy, high GDP per capita  
  → Represents **more developed countries**
- **Cluster 2**: Very wealthy and highly trade-oriented small group  
  → Represents **special high-income outliers**
- **Cluster 0**: Middle-income countries with moderate health and development indicators  
  → Represents **developing but relatively stable countries**

### Example Cluster Means

| Cluster | Child Mortality | Income | Life Expectancy | Total Fertility | GDP per Capita |
|---|---:|---:|---:|---:|---:|
| 0 | 21.61 | 12,801.07 | 73.00 | 2.28 | 6,581.81 |
| 1 | 90.79 | 3,870.70 | 59.21 | 4.97 | 1,900.26 |
| 2 | 4.13 | 64,033.33 | 81.43 | 1.38 | 57,566.67 |
| 3 | 5.18 | 44,021.88 | 80.08 | 1.79 | 42,118.75 |
| 4 | 130.00 | 5,150.00 | 60.50 | 5.84 | 2,330.00 |

## Small Cluster / Extreme Case Analysis

The notebook specifically discusses small clusters as potential extreme cases:

- **Cluster 2** contains only a few very wealthy countries
- **Cluster 4** contains only **Nigeria**, making it a strong outlier based on its feature pattern

This supports the idea that clustering can reveal not only general development categories, but also urgent individual cases.

## Aid Priority Ranking

A simple **need score** was created using development-related indicators such as:

- Higher `child_mort`
- Higher `total_fer`
- Lower `life_expec`
- Lower `income`
- Lower `gdpp`

Based on that scoring, the clusters were ranked from highest need to lowest need.

### Need Score Ranking

- **Cluster 4** → 219.382
- **Cluster 1** → 181.234
- **Cluster 0** → 93.443
- **Cluster 3** → 38.286
- **Cluster 2** → 18.233

The selected high-priority clusters were:

- **Cluster 4**
- **Cluster 1**

## Funding Allocation Strategy

The notebook proposes a funding allocation strategy for the **$100 million aid budget**.

### Cluster-Level Allocation

- **Cluster 4** → **$54.76M**
- **Cluster 1** → **$45.24M**

### Country-Level Observation

Because **Cluster 4** contains only **Nigeria**, Nigeria receives the largest individual allocation in the example strategy.

Countries in Cluster 1 share the remaining amount equally within that high-need group.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load and inspect the dataset
2. Validate data quality
3. Perform exploratory visualization
4. Standardize numeric features
5. Test multiple K values
6. Select the best K using silhouette score
7. Fit final K-Means model
8. Interpret cluster profiles
9. Rank clusters by development need
10. Propose a funding allocation strategy

## How to Run

1. Clone this repository
2. Open the notebook in Jupyter Notebook or JupyterLab
3. Install required libraries if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Run all cells in order

## Key Takeaways

- K-Means can separate countries into meaningful development-based groups
- Standardization is essential because the variables are on different scales
- Silhouette score helps choose a reasonable number of clusters
- Cluster interpretation is just as important as the clustering algorithm itself
- Unsupervised learning can support real-world policy decisions such as aid prioritization

## Possible Improvements

- Try **PCA** for dimensionality reduction and cluster visualization
- Compare with **Hierarchical Clustering** or **DBSCAN**
- Use more formal cluster validation metrics
- Build a more principled aid allocation formula
- Validate cluster patterns against external development indicators such as World Bank or UN data

## Author

Prepared as part of a machine learning / data science coursework project on clustering and development analysis.
