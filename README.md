# End-to-End-Cloud-Based-Data-Pipeline-for-EV-Population-Analytics-GCP-Snowflake

# Business Objective
As the global transition to Electric Vehicles (EVs) accelerates, organizations need real-time visibility into adoption trends and infrastructure requirements. This project implements a automated, low-latency data ecosystem to ingest, process, and analyze EV population data.

# Key Business Value:

- Automated Data Ingestion: Reduced manual reporting overhead by implementing a continuous "drop-and-load" pipeline using Snowpipe.

- Predictive Insights: Developed ML models to classify vehicle types (BEV vs. PHEV) with 99.9% accuracy, assisting in regional energy load forecasting.

- Market Intelligence: Delivered a Power BI suite to identify high-density EV zones, directly supporting strategic charging station placement.

# Data Architecture
<img width="451" height="258" alt="image" src="https://github.com/user-attachments/assets/40568699-0da1-4321-a62b-063a20325481" />

The framework follows a modern ELT (Extract, Load, Transform) pattern designed for high scalability and minimal maintenance.

- Ingestion: Automated Python-based transfer from local sources to Google Cloud Storage (GCS).

- Streaming Pipeline: Utilized GCP Pub/Sub and Snowflake Snowpipe for event-driven, real-time data loading.

- Warehousing & Transformation: Implemented a multi-tier storage strategy (Raw > Snapshot > Production) in Snowflake to ensure data traceability and ACID compliance.

- Analytics: Conducted Exploratory Data Analysis (EDA) and Feature Engineering within Snowflake Notebooks.

- Visualization: Developed an executive-facing Power BI Dashboard for regional EV distribution and manufacturer market share.

# Performance & Evaluation
To ensure the system is production-ready, I evaluated the pipeline against key performance metrics:

- Latency: Achieved near-instantaneous ingestion for standard batch sizes (approx. 43MB/186k records).

- Scalability: Tested across multiple dataset sizes to confirm Snowpipe’s ability to handle increasing throughput without manual intervention.

- Model Performance: Achieved an AUC score of 0.999 for EV type classification, ensuring highly reliable predictive reporting.

# Tech Stack
- Cloud: Google Cloud Platform (GCS, Pub/Sub, BigQuery)

- Data Warehouse: Snowflake (Snowpark, Snowpipe, SQL)

- Language: Python (Pandas, Scikit-Learn), SQL

- BI: Power BI
