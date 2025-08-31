# PySpark Data Engineering & Analysis on Credit Card Transactions

This project demonstrates a complete, end-to-end data engineering and analysis workflow on a messy, real-world credit card transaction dataset. The entire process is built using PySpark to handle data at scale and is structured to follow best practices in data processing, PII (Personally Identifiable Information) handling, and exploratory data analysis.

***

## Data Source
The dataset is from Kaggle and contains credit card transactions with various data quality issues.
* **Link:** [Credit Card Sample Data on Kaggle](https://www.kaggle.com/datasets/jinquan/cc-sample-data)

***

## Technical Workflow
The Jupyter Notebook is structured into four distinct phases, mimicking a real-world data pipeline:

* **Phase 1: Ingestion & Comprehensive Profiling:** The raw JSON data is ingested into a PySpark DataFrame. We perform a deep, programmatic profiling to identify all data quality issues (e.g., inconsistent nulls, varying timestamp formats, messy strings) and to determine the data's geographic context (US).
* **Phase 2: Data Cleaning & Transformation (The 'Silver' Table):** The raw data is transformed into a clean, structured, and validated table (`df_cleaned`). This table represents our "golden source" of truth, containing all original information in a high-quality format. It is considered highly sensitive and would be stored in a secure, access-restricted zone.
* **Phase 3: PII Sanitization & Final Validation (The 'Gold' Table):** The secure 'silver' table is used to create the final analytics base table (`df_analytics_base`). All PII is sanitized through hashing, generalization, and dropping of sensitive columns. This 'gold' table is safe for widespread analytical use.
* **Phase 4: EDA, Visualization & Insight Generation:** The final, secure table is explored to uncover fraud patterns. This phase uses visualizations to tell a data-driven story and concludes with a summary of insights.

***

## How to Run

### Prerequisites
* A Python environment (e.g., local, Google Colab)
* Kaggle Account & API Token

### 1. Clone the Repository
Clone this project to your local machine.

### 2. Set Up Kaggle Credentials
This notebook securely downloads the dataset using the Kaggle API. You can create a new API token in your Kaggle account settings by following the guideline from [Kaggle API Docs](https://www.kaggle.com/docs/api).

### 3. Install Dependencies
Install the required Python libraries.
```bash
pip install pyspark kagglehub seaborn matplotlib pandas
```

### 4. Run the Jupyter Notebook
Launch the Jupyter Notebook and run the cells sequentially from top to bottom.

***

## PII Handling Strategy
A robust, multi-layered strategy was used to manage and sanitize Personally Identifiable Information (PII), balancing data utility with the strict privacy requirements of the financial sector. The following techniques were applied to create the final, secure analytics table.

| Technique | PII Fields Affected | Rationale & Implementation |
| :--- | :--- | :--- |
| **Hashing (Tokenization)** | `person_name`, `cc_num` | To create irreversible, anonymous identifiers (`customer_id`, `cc_num_hash`) for analysis without exposing sensitive data. Implemented using a salted **SHA-256** algorithm to prevent reverse-engineering or dictionary attacks. |
| **Generalization** | `age`, `customer_lat`, `customer_long`| To reduce the precision of sensitive data, minimizing re-identification risk. The specific `age` is binned into a categorical `age_group`, and geographic coordinates are rounded to 2 decimal places to obscure exact household locations while retaining regional analytical value. |
| **Redaction (Dropping)** | `first_name`, `last_name`, `street`, `zip`, `dob`, original `age` & `cc_num`, etc. | The most direct method of protection. These PII fields are dropped because the **'gold' table is strictly for analytics purposes**, while the original, sensitive information is **preserved in the secure 'silver' table** for auditing. This is enforced by a final, explicit `select()` statement that acts as a security "airlock". |

***

## Summary of Key Findings
Our analysis revealed key overall fraud characteristics and uncovered two distinct, targeted attack profiles.

#### Overall Fraud Characteristics
* **Highly Imbalanced:** The overall fraud rate is approximately **0.58%**, making this a classic "needle in a haystack" problem that requires specialized modeling techniques.
* **High Value:** Across all segments, fraudulent transactions are, on average, nearly **8 times larger in value** than legitimate ones, indicating a focus on high-impact theft.

#### Profile 1: The "Early Morning Attack on the Elderly"
This pattern is characterized by opportunistic theft concentrated on older demographics.
* **Who:** Customers aged 55–64 and 65+, identified as among the highest-risk segments.
* **When:** A narrow, targeted window between 6 AM and 7 AM, when these customers are likely asleep.
* **How:** Conducted across the riskiest transaction categories, spanning both online and in-person channels. *(Further analysis could confirm which channels are most prevalent for this demographic.)*
* **Where:** Concentrated in shared fraud hubs such as Texas and Pennsylvania, along with unique hotspots including California, Oregon, and Florida.

#### Profile 2: The "Mid-Morning Attack on the Young"
This pattern highlights younger customers as another critical high-risk group, but with a different temporal footprint.
* **Who:** Customers under 18, often authorized users, who face a disproportionately high fraud rate that peaks strongly (~5.5%) in the late morning.
* **When:** A later morning window between 8 AM and 11 AM, possibly aligned with school hours.
* **How:** Executed through both online and in-person high-risk categories. *(Further analysis could confirm which channels are most prevalent for this demographic.)*
* **Where:** Found in major fraud hubs such as Texas and Pennsylvania, and in unique hotspots such as Georgia and Washington.