# Tata Online Retail Sales Analysis

A data cleaning and business-insight analysis of a UK-based online retailer's
2010–2011 transactions, prepared for an interactive Tableau dashboard. Completed as
part of the **Tata Data Visualisation: Empowering Business with Effective Insights**
virtual job simulation on [Forage](https://www.theforage.com/).

**Author:** Ryan Farid Pratama <br>
**Tech Stack:** Python · Pandas · Tableau

> **Scope:** This project covers data cleaning, transformation, and business
> analysis to answer the CEO's and CMO's questions, delivered as a Tableau
> dashboard. It is a data-analysis exercise; no production pipeline is built.

**Interactive dashboard (Tableau Public):**
[Tata Online Retail Sales Dashboard](https://public.tableau.com/app/profile/ryan.pratama7647/viz/TataOnlineRetailSalesDataVisualization/Dashboard)

---

## Business Context

The CEO and CMO of an online retailer are preparing strategic decisions on sales
expansion and are reviewing 2011 performance. The analysis answers four mandated
questions:

1. **(CEO)** 2011 monthly revenue time series and seasonal trends.
2. **(CMO)** Top 10 countries by revenue and quantity, **excluding the UK**.
3. **(CMO)** Top 10 customers by revenue.
4. **(CEO)** Regional product demand, **excluding the UK**, in a single visual.

---

## Approach

1. **Load** the raw transactions (541,909 rows, 8 columns).
2. **Explore** structure, data types, and missing values.
3. **Clean** — keep only valid sales (`Quantity ≥ 1` and `UnitPrice ≥ 0`), leaving
   **531,283 transactions**.
4. **Transform** — derive `Revenue = Quantity × UnitPrice`, parse `InvoiceDate`, and
   add `Year` / `Month` fields.
5. **Export** the cleaned CSV and build the dashboard in Tableau.

> **Note on customers:** customer-level findings (unique accounts, top-10 customers)
> count only rows with a non-null `CustomerID`, because the executive questions
> target identifiable customers. Revenue and unit totals still include all cleaned
> transactions.

---

## Key Findings

- **Seasonality:** 2011 revenue stayed stable (£523K–£771K/month) through August, then
  surged in Q4 to a **November peak of ~£1.51M** — more than double the H1 average.
  December's apparent dip reflects a partial month (records end 9 Dec 2011), not falling
  demand. *Recommendation: scale inventory and acquisition spend by Q3.*
- **International markets (excl. UK):** the **Netherlands (~£285K)** and **EIRE/Ireland
  (~£283K)** lead, followed by **Germany** and **France**. EIRE earns nearly the same
  revenue as the Netherlands with ~27% fewer units — higher basket value. **Australia
  (~£138K)** is the strongest non-European market.
- **Customer concentration:** the top 10 customers generated **~£1.54M**, led by two
  wholesale/B2B-style accounts (~£280K and ~£260K). *Recommendation: a VIP key-account
  program for the top accounts.*
- **Demand geography:** non-UK demand clusters in Western Europe (Netherlands, EIRE,
  Germany, France); Australia and Japan show proven long-haul demand.

---

## Repository Structure

```
.
├── data_cleaning.ipynb                              # Cleaning, transformation, and findings
├── tata_online_retail_clean.csv                     # Cleaned dataset exported for Tableau
├── Tata Online Retail Sales Data Visualization.twbx # Tableau workbook
├── LICENSE
└── README.md
```

---

## How to Run

```bash
pip install pandas
jupyter notebook data_cleaning.ipynb
```

Run the notebook top to bottom to reproduce the cleaned CSV, then open the `.twbx`
workbook in Tableau (or view the published dashboard linked above).

---

## Dataset

UCI Machine Learning Repository — *Online Retail*: all transactions of a UK-based,
registered non-store online retailer between 2010-12-01 and 2011-12-09.

- **Source:** [UCI — Online Retail Data Set](https://archive.ics.uci.edu/ml/datasets/online+retail)
- **Size:** 541,909 rows × 8 columns
- **Citation:** Chen, D., Sain, S. L., & Guo, K. (2012). *Data mining for the online
  retail industry: A case study of RFM model-based customer segmentation using data
  mining.* Journal of Database Marketing & Customer Strategy Management, 19(3), 197–208.
  doi:10.1057/dbm.2012.17
