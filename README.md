# Health Insurance EDA

**Exploratory data analysis of 1,000 health insurance records: missing data, outliers, visual checks and pre-processing for modelling.**

![Five rows are extreme in both BMI and charges](images/outliers-bmi-vs-charges.png)

*Five rows have BMI 53.3–64.7 and charges of $103k–$149k. No other row has a BMI above 40.0 or charges above $50,000.*

## Context

TC6244 Machine Learning lab, Universiti Kebangsaan Malaysia (UKM). The data file (`health_insurance_large.csv`) came with the course.

## What I did

1. **Overview.** 1,000 rows and 6 columns: age, gender, BMI, smoker, region and charges. Besides `describe()`, I checked the decimal places of every value.
2. **Missing data.** `bmi` has 20 blanks (2.0%) and `region` 15 (1.5%), with no overlap. Rows with gaps don't differ from the rest on age, charges, smoker or gender (all p > 0.05), so the gaps look random. I filled BMI with the median (29.2) and region with a new level, "Unknown", and kept all 1,000 rows.
3. **Outliers.** I used three methods: the IQR rule, the Z-score and Isolation Forest. All three flag the same 5 rows (CSV lines 302, 451, 950, 962 and 998). I removed them and kept an audit copy.
4. **Visual exploration.** Four plots on the 995 clean rows.
5. **Pre-processing.** Binary encoding for gender and smoker, one-hot encoding for region, and standard scaling for age and BMI.

## Findings

- **Five rows look like bad data, not high-risk patients.** Their BMIs have 14 decimal places while 975 of the 980 recorded BMIs have exactly one. They are extreme in BMI and charges at the same time, and no other row is extreme in either.
- **Those five rows create the only BMI–charges link.** The correlation is 0.18 with them and 0.05 without them.
- **Smokers do not pay more in this file.** Their median charge is $24,038 against $26,440 for non-smokers (Welch t-test p = 0.79).
- **There is no age trend.** Charges rise only about $26 per year of age (r = 0.026).
- **The data looks synthetic.** Charges and BMI are spread almost evenly between fixed limits. A Kolmogorov–Smirnov test against a uniform distribution gives p = 0.52 for charges and 0.87 for BMI, so uniformity can't be rejected. A model should not be expected to find strong patterns here.

![Correlation with and without the five outliers](images/correlation-with-without-outliers.png)

![Charges by smoking status](images/charges-by-smoker.png)

More plots are in [`images/`](images/).

## Why I removed the outliers

- They are only 0.5% of the data.
- They are extreme in two variables at once, and their precision differs from every other row. That points to entry or generation errors.
- Capping would create five artificial rows at the fences (BMI 50.46, charges $71,965). A log transform isn't needed: after removal, the skew of charges drops from 1.32 to 0.02.

## Tools

Python, pandas, NumPy, SciPy, scikit-learn, matplotlib, seaborn, Google Colab.

## How to run it

Open [`health_insurance_eda.ipynb`](health_insurance_eda.ipynb) in Jupyter or Google Colab and run all cells. It reads `data/health_insurance_large.csv`. In Colab, upload the file first or change the path in the first data cell.

## Limitations

- The data looks generated, so the findings describe this file, not real insurance customers.
- The scaler is fitted on all rows here for the demonstration. For modelling, it should be fitted on the training split only.

## Folder structure

```
health-insurance-eda/
├── README.md
├── health_insurance_eda.ipynb
├── data/       health_insurance_large.csv (1,000 rows)
└── images/     6 plots from the notebook
```

---

Author: Syeda Hafsa · [Portfolio](https://syedahafsa135.github.io/) · [LinkedIn](https://www.linkedin.com/in/syeda-hafsa-140324224)
