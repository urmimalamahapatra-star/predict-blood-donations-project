## Predict Blood Donations

This project predicts whether a donor will give blood at the next donation opportunity using the Taiwan Blood Transfusion Service dataset. It follows the classic RFMTC framework and builds a simple, interpretable baseline with Logistic Regression, comparing it with an automated pipeline search via TPOT.

### Dataset
- File: `datasets/transfusion.data`
- Columns (RFMTC):
  - Recency (months)
  - Frequency (times)
  - Monetary (c.c. blood)
  - Time (months)
  - Target: whether the donor gave blood in March 2007 (0/1)

### Environment Setup
You can run everything from the notebook. Required Python packages include:
- pandas, numpy
- scikit-learn
- tpot (and its dependencies)

Within the notebook, TPOT is installed via a cell: `%pip install tpot`.

### How to Run
1. Open `notebook.ipynb`.
2. Run cells in order. The notebook will:
   - Load and inspect the dataset
   - Create the `target` column
   - Check class balance (target incidence)
   - Split train/test with stratification
   - Try TPOT for model selection
   - Apply log normalization to reduce variance
   - Train Logistic Regression and evaluate AUC

### Results (AUC)
- TPOT best pipeline AUC: ~0.767
- Logistic Regression (with log normalization): ~0.789

Logistic Regression provided a slightly better AUC than TPOT in this run and remains fully interpretable.

### Repository Structure
```
datasets/
  transfusion.data
notebook.ipynb
README.md
```

### Notes
- Results may vary slightly between runs due to randomness; a fixed `random_state=42` is used where applicable.
- For privacy on platforms like GitHub, consider using a no‑reply email in your Git config.