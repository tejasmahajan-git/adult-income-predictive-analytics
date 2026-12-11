# Adult Income Predictive Analytics

**Adult Income Classification into High (`>50K`) and Low (`<=50K`) Income Groups**

A supervised machine learning classification project built on the UCI Adult Census dataset to predict high-income earners (`>50K`) and derive actionable drivers for targeted customer segmentation and marketing resource allocation.

## Dataset & Preparation

- **Source:** UCI Adult Census dataset (`Adult_Income.xlsx`).
- **Data Cleaning:** Removed `1,842` rows containing missing (`?`) values; consolidated `15+` occupation categories into `6` business-aligned occupational segments.
- **Target Variable:** Binary income indicator (`1` = `>50K`, `0` = `<=50K`), preserving the `75% / 25%` class distribution.
- **Predictors:** `14` demographic, socioeconomic, and occupational features (`education`, `education_num`, `marital_status`, grouped `occupation`, `relationship`, `race`, `sex`, `capital_gain`, `capital_loss`, `hours_per_week`, `native_country`, etc.).

## Methodology & Validation

- **Stratified Split (70 / 15 / 15):**
  - **Training:** `23,459` rows
  - **Validation:** `3,351` rows
  - **Test (held-out):** `3,352` rows
- **Algorithm:** **Bootstrap Forest (Random Forest)** in JMP configured with `69` decision trees and `10` predictors sampled per split.
- **Evaluation:** Assessed generalization via confusion matrices, classification accuracy across partitions, and ROC/AUC curves.

## Key Results

- **Test Accuracy:** **85.9%** on the unseen test set (`3,352` rows), closely tracking training accuracy (**87.4%**, a `1.5%` gap indicating minimal overfitting).
- **Discriminative Power:** **0.913 AUC** on ROC evaluation.
- **Business Impact:** Provides interpretable variable-importance drivers and scoring formulas for targeting high-income customer segments.

## Tools Used

- **JMP** (Data partitioning, Bootstrap Forest modelling, ROC/AUC & confusion matrix evaluation)
- **Microsoft Excel** (UCI Adult Census dataset)

## Repository Structure

```text
adult-income-predictive-analytics/
├── data/
│   └── Adult_Income.xlsx             # Cleaned/prepared census dataset
└── report/
    └── PA Prj B 3.docx               # Full predictive analytics report
```
