Phishing Website Detection

A Machine Learning project that aims to detect phishing websites and distinguish them from legitimate websites using classification algorithms.

Project Overview

Phishing websites imitate trusted websites to deceive users into sharing sensitive information. This project explores how machine learning can help identify phishing websites using URL, domain, and webpage features.

Dataset

* Source: Kaggle – Phishing Website Detector
* Total Records: 11,054
* Input Features: 30
* Classes: 2
    * Phishing: 4,897 (44.3%)
    * Legitimate: 6,157 (55.7%)

Machine Learning Algorithms

Six classification algorithms were compared:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. AdaBoost
6. XGBoost

Methodology

* Data analysis and preprocessing.
* Feature and target preparation.
* Train/test split (70/30).
* Exact feature overlap analysis.
* Five-fold Stratified Grouped Cross-Validation.
* Overfitting analysis.
* Hyperparameter tuning using GridSearchCV.
* Model comparison and evaluation.

Key Challenge

During the initial evaluation, 60.63% of the test records had an exact feature match in the training set.

To address this issue, Stratified Grouped Cross-Validation was used to ensure that identical feature combinations remained in the same fold.

Results

Model	Mean Phishing F1-Score
XGBoost	95.10%
Random Forest	94.88%
Decision Tree	92.51%
Logistic Regression	91.36%
KNN	90.69%
AdaBoost	89.89%

Final Model: Random Forest

Random Forest was selected as the final model because of its consistency across the five grouped folds.

* Accuracy: 95.48%
* Precision: 95.40%
* Recall: 94.38%
* Mean Phishing F1-Score: 94.88%
* F1 Standard Deviation: 0.56

Feature Importance

Permutation importance highlighted important features, including:

* AnchorURL
* HTTPS

Tools & Technologies

* Python
* Google Colab
* Pandas
* Scikit-learn
* XGBoost
* Machine Learning

Future Work

Evaluate the models using newer, independently collected phishing and legitimate websites to further assess their generalization ability.

Project Files

* Data_mining_project (4).ipynb – Jupyter Notebook containing the project code, experiments, and results.

⸻

University of Hail – Data Mining Project
