# FeatureLab - Store Sales Feature Engineering

## 📌 Project Overview

**FeatureLab** is a practical feature engineering project based on the **Kaggle Store Sales - Time Series Forecasting** dataset.

The project focuses on transforming raw retail sales data into a machine-learning-ready dataset using time-based, promotional, economic, interaction, lag, and rolling statistical features.

The project also includes **target leakage prevention** and **train/test feature alignment**.

---

## 🎯 Objective

The main objective of this project is to demonstrate how feature engineering can improve the representation of large-scale retail time-series data for machine learning and sales forecasting.

---

## 📊 Dataset

**Dataset:** Kaggle Store Sales - Time Series Forecasting

The dataset contains daily sales information for stores and product families along with promotional, transaction, oil-price, and holiday information.

### Original Dataset

| Dataset |      Rows | Columns |
| ------- | --------: | ------: |
| Train   | 3,000,888 |      11 |
| Test    |    28,512 |      10 |

### Important Columns

* `date`
* `store_nbr`
* `family`
* `sales`
* `onpromotion`
* `city`
* `type_of_store`
* `cluster`
* `dcoilwtico`
* `transactions`
* `n_holidays`

---

## 🛠️ Feature Engineering

More than **20 engineered features** were created.

### 1. Date Features

* `year`
* `month`
* `day`
* `day_of_week`
* `week_of_year`
* `quarter`
* `day_of_year`
* `is_weekend`

### 2. Cyclical Features

Calendar cycles were represented using:

* `month_sin`
* `month_cos`
* `day_of_week_sin`
* `day_of_week_cos`

### 3. Promotion Features

* `promotion_log`
* `promotion_ratio`
* `promotion_per_store`

### 4. Oil Price Features

* `oil_price_missing`
* `oil_log`
* `oil_change_1d`
* `oil_pct_change`

### 5. Interaction Features

* `store_cluster`
* `store_family`

### 6. Holiday Feature

* `has_holiday`

### 7. Lag Features

Historical sales information was captured using:

* `sales_lag_1`
* `sales_lag_7`
* `sales_lag_14`
* `sales_lag_30`

### 8. Rolling Features

Rolling statistics were created using:

* `sales_rolling_mean_7`
* `sales_rolling_mean_14`
* `sales_rolling_mean_30`
* `sales_rolling_std_7`

---

## 🔐 Target Leakage Prevention

Features that directly depended on the current `sales` target were removed from the final feature set.

Removed features included:

* `sales_per_transaction`
* `sales_change_1d`
* `sales_change_7d`
* `sales_change_14d`
* `sales_vs_rolling_7`
* `store_avg_sales`
* `family_avg_sales`
* `store_family_avg_sales`

This step helps prevent the model from receiving information derived from the target during training.

---

## 🔄 Train/Test Alignment

The final datasets were checked to ensure that both datasets contained the same predictive features.

```text
Train Features: 39
Test Features: 39

Features missing in Test: 0
Features missing in Train: 0

Common Features: 39
```

The `sales` column remains only in the training dataset as the target variable.

---

## 📈 Final Dataset

| Dataset          |      Rows | Columns |
| ---------------- | --------: | ------: |
| FeatureLab Train | 3,000,888 |      40 |
| FeatureLab Test  |    28,512 |      40 |

### Final Train Dataset

* 39 predictive features
* 1 target column: `sales`

### Final Test Dataset

* 39 predictive features

---

## 💻 Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook
* Kaggle Dataset
* Time-Series Feature Engineering

---

## 📂 Project Structure

```text
FeatureLab-Store-Sales/
│
├── README.md
├── FeatureLab.ipynb
├── sample_train.csv
└── sample_test.csv
```

> The complete processed datasets are large, so the full CSV files are kept locally rather than uploaded to GitHub.

---

## 🧠 Key Learning Outcomes

This project demonstrates practical experience with:

* Datetime feature extraction
* Cyclical encoding
* Log transformations
* Ratio features
* Feature interactions
* Missing-value indicators
* Time-series lag features
* Rolling statistics
* Target leakage prevention
* Train/test feature alignment
* Large dataset processing
* Memory-efficient data handling

---

## 🚀 Future Scope

The engineered dataset can be used for further machine-learning experiments such as:

* Sales forecasting
* Regression models
* Random Forest
* Gradient Boosting
* XGBoost
* LightGBM
* Time-series forecasting
* Store-level demand prediction

---

## 🏁 Final Result

The FeatureLab pipeline successfully transformed the raw Store Sales dataset into a feature-rich machine-learning-ready dataset with **39 common predictive features** across training and test data.

The project is ready for the next stage: **model training and sales prediction**.

---

## 👤 Author

**Ushali**

### Project: FeatureLab - Store Sales Feature Engineering

### Dataset: Kaggle Store Sales - Time Series Forecasting
