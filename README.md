# 🏥 Healthcare Data Analysis

## 📌 Project Overview
This project focuses on analyzing medical appointment data to identify patterns related to patient attendance and missed appointments (No-shows).

The analysis explores patient demographics, medical conditions, SMS reminders, waiting periods, and appointment weekdays to discover useful insights that may support better healthcare appointment management.

## 🎯 Project Objectives
- Analyze patient demographics.
- Identify the most common medical conditions.
- Calculate appointment attendance and no-show rates.
- Explore the relationship between SMS reminders and no-shows.
- Analyze how waiting periods affect appointment attendance.
- Identify weekday attendance patterns.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Dataset
**Medical Appointment No Shows Dataset**

- Total appointment records: 110,527
- Records after cleaning: 110,526
- Source: [Kaggle – Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)

## 🔍 Data Analysis Process
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Patient Demographic Analysis
5. Disease Analysis
6. Appointment Attendance Analysis
7. SMS Reminder Analysis
8. Waiting Time Analysis
9. Weekday Analysis
10. Data Visualization

## 📊 Key Findings
- Overall appointment attendance rate: **79.81%**
- Overall no-show rate: **20.19%**
- Average patient age: **37.09 years**
- Most common age group: **Adults**
- Most common recorded gender: **Female**
- Most common analyzed medical condition: **Hypertension**
- Highest no-show rate by waiting group: **31–60 days (34.15%)**
- Highest weekday no-show rate: **Saturday (23.08%)**

### 📱 SMS Reminder Analysis
Patients who received SMS reminders had a no-show rate of 27.57%, compared to 16.70% among those who did not receive SMS reminders. This is an observed association and does not establish that SMS reminders cause missed appointments.

## 🖥️ Dashboard Preview

![Healthcare Dashboard](Healthcare_Dark_Blue_Final.png)

## 📁 Project Files
- `Healthcare_Data_Analysis.ipynb` – Complete Python analysis
- `KaggleV2-May-2016.csv` – Original dataset
- `Healthcare_Dark_Blue_Final.png` – Final dashboard

## ▶️ How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/vibodha-samarasinghe/Healthcare-Data-Analysis.git
   ```

2. Navigate to the project folder:
   ```bash
   cd Healthcare-Data-Analysis
   ```

3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

5. Open `Healthcare_Data_Analysis.ipynb` and run the cells.

## 👩‍💻 Author
**Vibodha Yasasvi Walallavita Samarasinghe**

ICT Undergraduate | Data Analysis Enthusiast

---

*This project was developed for educational and portfolio purposes.*
