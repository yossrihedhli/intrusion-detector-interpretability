# Explain an Intrusion Detector – Machine Learning Interpretability

## 1. Project Overview

This project develops and evaluates a supervised Machine Learning system for binary network intrusion detection using the **UNSW-NB15 dataset**.

The main objective is not only to classify network traffic as normal or malicious, but also to understand how the models make their decisions through explainability techniques.

Three Machine Learning algorithms are compared:

- Logistic Regression
- Random Forest
- XGBoost

The project also uses SHAP and Permutation Feature Importance to interpret model predictions and investigate the features that influence intrusion detection.

## 2. Dataset

**Dataset:** UNSW-NB15  
**Source:** [UNSW Canberra – UNSW-NB15 Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

The dataset contains normal network activities and nine categories of attacks:

- Fuzzers
- Analysis
- Backdoors
- DoS
- Exploits
- Generic
- Reconnaissance
- Shellcode
- Worms

### Dataset statistics

The official training and testing files were used separately.

| Dataset | Records | Normal | Attack |
|---|---:|---:|---:|
| Training | 175,341 | 56,000 | 119,341 |
| Testing | 82,332 | 37,000 | 45,332 |
| Total | 257,673 | 93,000 | 164,673 |

The binary target is `label`:

- `0`: Normal traffic
- `1`: Attack traffic

The `id` column was removed because it is an identifier. The `attack_cat` column was excluded from model inputs to prevent target leakage. It was only used for attack-category analysis after prediction.

The original dataset provides 42 input features: 39 numerical and 3 categorical. The final reduced Random Forest uses 39 features after removing sttl, ct_state_ttl and swin.

## 3. Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn
- Joblib

All experiments were performed using CPU-based computation.

## 4. Project Methodology

### 4.1 Data exploration and preprocessing

The following operations were performed:

- Loaded the official training and testing datasets.
- Explored dataset structure, features and class distributions.
- Checked missing values, duplicate records and infinite values.
- Removed identifier and target-leaking columns from model inputs.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used a ColumnTransformer to combine preprocessing operations.

No missing values, duplicate rows or infinite values were detected in the supplied datasets.

### 4.2 Data splitting

The official training set was divided into:

- 80% training subset
- 20% validation subset

The split was stratified and used `random_state=42`.

The official testing set was kept separate and was not used during model training, preprocessing fitting or validation-based model selection.

### 4.3 Model training

Three supervised classifiers were trained and compared:

1. Logistic Regression – baseline model.
2. Random Forest – ensemble of decision trees.
3. XGBoost – gradient boosting classifier.

Hyperparameters were selected using simple configurations appropriate for CPU execution.

### 4.4 Model evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Precision-Recall AUC (PR-AUC)
- ROC-AUC
- Training time
- Inference time
- Confusion matrices
- Classification reports

PR-AUC was included because intrusion detection is a classification problem where identifying attacks and controlling false alerts are both important.

## 5. Validation Results

The following results were obtained on the validation subset:

| Model | Accuracy | Precision | Recall | F1-score | PR-AUC | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9364 | 0.9237 | 0.9883 | 0.9549 | 0.9917 | 0.9843 |
| Random Forest | 0.9570 | 0.9581 | 0.9796 | 0.9687 | 0.9969 | 0.9935 |
| XGBoost | 0.9552 | 0.9582 | 0.9767 | 0.9674 | 0.9964 | 0.9925 |

Random Forest achieved the highest validation F1-score and PR-AUC. XGBoost achieved competitive results with a shorter training time.

## 6. Model Interpretability

Interpretability was an important part of this project.

### 6.1 Random Forest Feature Importance

The built-in feature importance of Random Forest was calculated to identify features that contributed most to the model.

### 6.2 Permutation Importance

Permutation Importance was computed on validation samples using average precision as the scoring metric.

The ranking was compared with the built-in Random Forest importance ranking.

The Spearman rank correlation was approximately **0.6342**, indicating moderate positive agreement between the two methods.

### 6.3 SHAP Explainability

SHAP TreeExplainer was used to interpret the Random Forest classifier.

- 500 validation samples were used for global explanations.
- SHAP summary and bar plots were generated.
- Five individual predictions were investigated:
  - Two True Positives
  - Two False Positives
  - One False Negative

These explanations help identify which features contributed positively or negatively to individual attack predictions.

## 7. Security Analysis and Feature Ablation

A feature ablation experiment was performed by removing three highly ranked features:

- `sttl`
- `ct_state_ttl`
- `swin`

The reduced Random Forest was retrained using the same general hyperparameter configuration.

### Validation comparison

| Model | Precision | Recall | F1-score | PR-AUC |
|---|---:|---:|---:|---:|
| Original Random Forest | 0.9581 | 0.9796 | 0.9687 | 0.9969 |
| Reduced Random Forest | 0.9586 | 0.9806 | 0.9695 | 0.9968 |

The reduced model achieved a slightly higher F1-score, while PR-AUC decreased marginally.

The small performance difference suggests that other features may provide complementary or redundant information. This experiment does not prove that the removed features are artificial or represent data leakage.

## 8. Model Stability

The Random Forest model was evaluated across three stratified train-validation splits using random seeds 21, 42 and 100.

| Metric | Mean | Standard Deviation |
|---|---:|---:|
| Precision | 0.95709 | 0.00146 |
| Recall | 0.98183 | 0.00233 |
| F1-score | 0.96930 | 0.00049 |
| PR-AUC | 0.99688 | 0.00007 |

The small standard deviations indicate consistent validation performance under the three tested experimental configurations.

This result does not guarantee the same performance on other network environments.

## 9. Final Evaluation on the Official Test Set

The reduced Random Forest was selected based on validation results and evaluated on the official testing dataset.

### Final test metrics

| Metric | Result |
|---|---:|
| Accuracy | 0.86590 |
| Precision | 0.81012 |
| Recall | 0.98802 |
| F1-score | 0.89027 |
| PR-AUC | 0.98620 |
| ROC-AUC | 0.98166 |

### Confusion Matrix

| | Predicted Normal | Predicted Attack |
|---|---:|---:|
| Actual Normal | 26,502 | 10,498 |
| Actual Attack | 543 | 44,789 |

The model detected 44,789 attacks out of 45,332, corresponding to an attack recall of approximately 98.80%.

However, it incorrectly classified 10,498 normal samples as attacks. This indicates a relatively high false-positive rate and could result in an excessive number of alerts in a real Security Operations Center (SOC).

The difference between validation F1-score (0.9695) and test F1-score (0.8903) also highlights a generalization gap that must be considered.

### Detection by attack category

| Attack Category | Total | Detected | Recall |
|---|---:|---:|---:|
| Fuzzers | 6,062 | 5,566 | 91.82% |
| Shellcode | 378 | 376 | 99.47% |
| Exploits | 11,132 | 11,095 | 99.67% |
| Reconnaissance | 3,496 | 3,492 | 99.89% |
| DoS | 4,089 | 4,085 | 99.90% |
| Backdoor | 583 | 583 | 100% |
| Analysis | 677 | 677 | 100% |
| Generic | 18,871 | 18,871 | 100% |
| Worms | 44 | 44 | 100% |

Fuzzers represent the main source of missed attacks, accounting for 496 of the 543 false negatives.

Results for categories with small sample sizes should be interpreted carefully.

## 10. Project Structure

```text
intrusion-detector-interpretability/
│
├── data/
│   ├── raw/
│   │   ├── UNSW_NB15_training-set.csv
│   │   ├── UNSW_NB15_testing-set.csv
│   └── processed/
│
├── notebooks/
│   └── 01_intrusion_detection_interpretability.ipynb
│
├── models/
│   ├── final_random_forest.joblib
│   └── final_preprocessor.joblib
│
├── reports/
│   ├── final_test_metrics.csv
│   ├── final_confusion_matrix.csv
│   ├── final_classification_report.csv
│   ├── model_comparison.csv
│   ├── importance_comparison.csv
│   ├── random_forest_importance.csv
│   ├── permutation_importance.csv
│   ├── ablation_results.csv
│   ├── stability_results.csv
│   ├── attack_category_detection.csv
│   └── figures/
│       ├── attack_category_detection.png
│       ├── feature_ablation.png
│       ├── final_confusion_matrix.png
│       ├── final_precision_recall_curve.png
│       ├── model_comparison.png
│       ├── model_stability.png
│       ├── permutation_importance.png
│       ├── random_forest_importance.png
│       ├── shap_bar.png
│       └── shap_summary.png
│
├── src/
├── requirements.txt
├── README.md
└── .gitignore
```

## 11. Installation and Execution

### Requirements

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

### Run the notebook

From the project root directory:

```bash
python -m notebook notebooks/01_intrusion_detection_interpretability.ipynb
```

Open:

```text
notebooks/01_intrusion_detection_interpretability.ipynb
```

Execute the notebook cells in order.

The original UNSW-NB15 CSV files must be placed in `data/raw/`.

### Load the saved model

The final model and preprocessing object can be loaded using Joblib:

```python
import joblib

model = joblib.load("models/final_random_forest.joblib")
preprocessor = joblib.load("models/final_preprocessor.joblib")
```

For new input data, apply the same feature selection used by the reduced model before transforming it with the saved preprocessor.

## 12. Limitations and Future Improvements

Despite the high attack recall, the final model has several limitations:

- A relatively high number of false-positive predictions.
- Lower performance on Fuzzers compared with other attack categories.
- A noticeable performance gap between validation and official testing results.
- Evaluation on a benchmark dataset does not guarantee performance on real network traffic.
- Some dataset features may reflect collection-specific characteristics.

Possible future improvements include:

- Investigating the causes of false positives.
- Improving detection of Fuzzers attacks.
- Evaluating decision thresholds to balance recall and false alerts.
- Testing on additional and more recent network datasets.
- Investigating feature robustness across different network environments.

## 13. References

1. N. Moustafa and J. Slay, "UNSW-NB15: A comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set)," *Military Communications and Information Systems Conference (MilCIS)*, 2015. [DOI: 10.1109/MilCIS.2015.7348942](https://doi.org/10.1109/MilCIS.2015.7348942).

2. UNSW Canberra, [The UNSW-NB15 Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset).

3. S. M. Lundberg and S.-I. Lee, "A Unified Approach to Interpreting Model Predictions," *Advances in Neural Information Processing Systems*, 2017. [SHAP paper](https://papers.nips.cc/paper/7062-a).

---

**Project:** Explain an Intrusion Detector – Machine Learning Interpretability  
**Dataset:** UNSW-NB15  
**Task:** Binary Network Intrusion Detection  
**Final Model:** Reduced Random Forest
