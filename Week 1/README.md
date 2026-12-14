# Week 1 – Sample Superstore Data Analysis

## 📌 Project Description

The Sample Superstore Data Analysis project uses Python to explore sales-related information and build a Machine Learning model. The main purpose is to understand the dataset, prepare the data, and predict sales using Linear Regression.

## 🎯 Key Goals

- Explore the Sample Superstore dataset.
- Understand the structure of the data.
- Perform data cleaning and preprocessing.
- Identify important numerical features.
- Apply Linear Regression.
- Predict sales values.
- Measure prediction accuracy.

## 🔧 Tools & Libraries

| Tool         | Purpose              |
| ------------ | -------------------- |
| Python       | Programming          |
| Pandas       | Data manipulation    |
| NumPy        | Numerical operations |
| Matplotlib   | Data visualization   |
| Scikit-learn | Machine Learning     |

## 📁 Dataset Information

The project uses the Sample Superstore dataset.

- Total Records: 9,994
- Total Original Features: 21
- Dataset contains customer, product, order, sales, discount, quantity, and profit details.

## 🚀 Workflow

**Step 1 – Data Loading**

Imported the dataset using Pandas and displayed the initial records.

**Step 2 – Data Understanding**

Used `head()`, `tail()`, `shape`, `columns`, `info()`, and `describe()` to understand the dataset.

**Step 3 – Data Preprocessing**

Converted Quantity, Discount, and Sales columns into numerical formats and handled missing values in selected columns.

**Step 4 – Feature Selection**

Selected:

- Quantity
- Discount

Target:

- Sales

**Step 5 – Data Splitting**

Divided the dataset into training and testing data using an 80:20 ratio.

**Step 6 – Model Training**

Applied the Linear Regression algorithm and trained the model using training data.

**Step 7 – Prediction**

Generated predicted sales values using the testing dataset.

**Step 8 – Evaluation**

Evaluated the model using Mean Absolute Error and R² Score.

## 📊 Performance Results

| Evaluation Metric | Result |
| ----------------- | -----: |
| MAE               | 274.98 |
| R² Score          | 0.0363 |

## 📌 Final Outcome

The project demonstrates the complete basic workflow of a Machine Learning task, starting from dataset exploration and preprocessing to model training, prediction, and evaluation.

It provides practical experience in using Python libraries and understanding Linear Regression for sales prediction.

## 👩‍💻 Author

**Vigneswari**


