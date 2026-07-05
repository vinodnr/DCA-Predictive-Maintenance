# DCA-Predictive-Maintenance

Reproducibility package for the manuscript:

> **Beyond Predictive Accuracy: Decision Curve Analysis for Evaluating Predictive Maintenance Models Under Regime Shift**

Status: Under review at *Reliability Engineering & System Safety*.

---

# Repository Structure

```text
DCA-Predictive-Maintenance/
├── notebooks/
│   ├── DCA_Predictive_Maintenance_Full.ipynb
│   └── DCA_Predictive_Maintenance_Reproduce.ipynb
├── figures/
├── models/
├── processed_data/
├── results/
├── README.md
├── requirements.txt
└── LICENSE
```

---

# Quick Reproduction of Results

This repository provides a lightweight workflow that reproduces all published results without requiring raw data downloads or model retraining.

## Steps

1. Open `/notebooks/DCA_Predictive_Maintenance_Reproduce.ipynb` in Google Colab.
2. Download `/processed_data/processed_data_and_models.zip` from the GitHub Releases page.
3. Select **Runtime → Run all**.
4. Upload the archive processed_data_and_models.zip when prompted.


The notebook reproduces:

- All manuscript tables
- All manuscript figures
- Decision curves
- Calibration plots
- AUDC calculations
- Bootstrap confidence intervals

No raw data preprocessing or model retraining is required.

---

# Full Pipeline Execution

To reproduce the complete experimental pipeline from the original datasets:

1. Open `notebooks/DCA_Predictive_Maintenance_Full.ipynb` in Google Colab.
2. Download the raw datasets from the sources listed below.
3. Upload the raw dataset files when prompted.
4. Select **Runtime → Run all**.

The notebook performs:

- Data preprocessing
- Feature engineering
- Model training
- Probability calibration
- Regime-shift evaluation
- Decision Curve Analysis
- Figure and table generation

Intermediate outputs are automatically saved:

- Preprocessed datasets
- Trained models
- Calibration models
- Generated figures and tables

---

# Raw Datasets

The original datasets are not redistributed due to third-party licensing terms.

## C-MAPSS Turbofan Dataset

NASA Prognostics Data Repository

https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data

## FEMTO-ST PRONOSTIA Bearing Dataset

IEEE PHM 2012 Prognostic Challenge

https://www.kaggle.com/datasets/alanhabrony/ieee-phm-2012-data-challenge

---

# Software Environment

Tested using:

- Python 3.10
- Google Colab
- TensorFlow 2.13
- XGBoost 2.0

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

# Citation

If you use this repository, please cite:

```text
Vinod Nagarajan R.
Beyond Predictive Accuracy: Decision Curve Analysis for Evaluating
Predictive Maintenance Models Under Regime Shift.
Under review.
```

After publication, this citation will be updated with the final DOI.

---

# License

This repository is released under the MIT License. See `LICENSE` for details.

---

# Reproducibility Statement

All code, processed datasets, trained model weights, calibration models, and scripts necessary to reproduce the results reported in the manuscript are provided in this repository or its release assets.# DCA-Predictive-Maintenance