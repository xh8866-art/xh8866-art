![Kevin Huang - Data Analytics, Data Engineering and Predictive Modeling](./banner-v2.svg)

### Data Analytics · Data Engineering · Predictive Modeling | MS Applied Data Science, University of Chicago

[![LinkedIn](https://img.shields.io/badge/LinkedIn-xinyaohuang3024-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/xinyaohuang3024/)
![UChicago](https://img.shields.io/badge/MS%20Applied%20Data%20Science-University%20of%20Chicago-800000?style=for-the-badge)
![Cornell](https://img.shields.io/badge/BS%20Information%20Science-Cornell-B31B1B?style=for-the-badge)
![Open to relocation](https://img.shields.io/badge/Open%20to%20relocation-2EA043?style=for-the-badge)

I like the part of analytics where a messy dataset turns into a decision someone can act on, and I check that the numbers hold up before I say so.

I'm an **MS student in Applied Data Science at the University of Chicago** (2-year thesis track, expected May 2028), after a **B.S. in Information Science from Cornell** (Data Science & UIUX concentration, Business minor, GPA 3.7). I've worked on the analytics side, with social media KPIs, donor and survey data, and an admissions-scoring model. I've also worked on the engineering side, with drone sensor pipelines and a GCP data pipeline for H-1B sponsorship data.

---

## Value delivered

**Donor outreach moved from monthly to every two months** — as a community data analyst for the Community Foundation of Tompkins County, I analyzed survey, grant and demographic data over 2+ years, found that most donors preferred less frequent contact, and the foundation changed its schedule, which increased donations. I also built Tableau and Power BI dashboards for every dataset and presented them monthly to the board.

**WeChat views per post up from 50–100 to 150+** — analyzed engagement across WeChat, Douyin and RedNote, recommended posting schedules, and tracked daily KPIs in Excel and SQL. Each post generated 5–7 direct messages a day, and 2–3 of them became purchases.

**Fieldwork 2–3x faster** — at the Cornell Biological Field Station, I automated survey flights and footage processing and co-developed the data pipelines. I used Python, SQL, OpenCV and GIS to study how Bird Island and its birds changed after storms.

**85%+ accuracy on 100+ real applicants** — at DreamMatch, I built a weighted-scoring admissions model with SQL, pandas and Jupyter, fed by a bronze-silver-gold pipeline. It matched actual outcomes, for example 17 predicted acceptances out of 20 applications, which was the actual total. I also added a simulator that shows how higher scores or more activities change the predicted result.

**1.75M H-1B records ingested, 12.6K live job events streamed** — owned ingestion and the streaming job for a four-person GCP data engineering project (details below).

**Test AUC 0.775 on cart abandonment** — owned the interpretation and recommendations for a five-person logistic regression project (details below).

---

## How I work

| As an analyst | As a builder |
| --- | --- |
| Start from the decision the numbers need to support | Python and SQL pipelines from raw data to model to chart |
| Say what a result does and doesn't show, such as association vs. cause, and which groups are too small to trust | Bronze-silver-gold layers, replayable and duplicate-free output |
| Turn findings into recommendations a team can A/B test | Spark Structured Streaming and Snowflake loads that reconcile exactly |
| Present to non-technical audiences, from a foundation board to a marketing team | Tableau, Power BI and Excel dashboards for the last mile |

---

## Stack

**Languages & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Cloud & Data Engineering**

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark%20Structured%20Streaming-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![ETL/ELT](https://img.shields.io/badge/ETL%20%2F%20ELT-0B6A0B?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Analytics & Visualization**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

**Languages:** English and Mandarin (bilingual)

---

## Selected work

**[Who Sponsors? — live H-1B sponsorship intelligence](https://github.com/haokang-uchicago/who-sponsors-h1b)** — Cloud-Native Data Engineering final project (team of 4). The pipeline answers one question for international job seekers: which open roles right now are at employers that have actually sponsored H-1B, at what wage level, and with what approval record. Batch data from DOL, USCIS and OFLC (1.75M records) lands in a GCS lakehouse and flows through Databricks into Snowflake and Cloud SQL, with a Streamlit app and an MCP server on top.
- **My part:** I owned **ingestion**, which includes the downloaders and the job-board poller, and the **Spark Structured Streaming job** on Databricks. The job turns 15-minute job-board snapshots for 55 employers into 12.6K OPENED / CLOSED / CHANGED events, with replayable, duplicate-free output. Downstream Snowflake loads reconciled exactly.
- **Also shipped:** the Cloud SQL `job_posting` upsert from the streaming state table, and a notebook that traces three employers (Stripe, Databricks, Cognizant) through the pipeline's first stage.

**[Cart Abandonment Prediction](https://github.com/TeresaWww/cart-abandonment-prediction)** — Statistical Models course project (team of 5). Logistic regression on Google Merchandise Store sessions with at least one add-to-cart, using the public BigQuery Google Analytics sample.
- **My part:** I owned **interpretation and project management**. I used SHAP and odds ratios to explain the model (test AUC 0.775).
- **Findings:** geography drives 47% of total SHAP importance, and mobile sessions have 1.83x the odds of abandoning compared with desktop. The four lowest-risk deciles hold 73% of purchases. Recommendations focus on US first-visit mobile shoppers and are framed as A/B tests, since the data shows association rather than cause.

**Therapist Bot** — an interactive virtual healthcare app that remotely supports mental health patients, built with Java, HTML, CSS and JavaScript (2023).

---

## Education

**MS, Applied Data Science — University of Chicago** (expected May 2028, 2-year thesis track) · Cloud-Native Data Engineering, Machine Learning, Statistical Models

**BS, Information Science — Cornell University** (May 2026) · Data Science & UIUX concentration · Business minor · GPA 3.7

---

## Track record

**Cornell** — Teaching Assistant, data analysis and visualization (2025–26) · **Community Foundation of Tompkins County** — Community Data Analyst (2023–26) · **Cornell Biological Field Station** — Drone Software & Data Analytics Intern (2025) · **DreamMatch** — Data Analytics Intern (2024) · Cornell Autonomous Drone Project Team (electrical subteam, flight code) · Cornell Venture & Entrepreneur Club (TMT subteam project manager) · Cornell ACSU (academic officer)

Whether it's drone footage, donor surveys or job-board snapshots, the job is the same: get the data into a shape people can trust, then say plainly what it does and doesn't show.
