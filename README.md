# Clinical-trail-SQL-Analysis
SQL analysis of Bell's Palsy clinical trial data using SQLite.
Overview
This project analyses a clinical trial dataset of 494 patients in four treatment groups, using DB Browser for SQLite (Clinical_trail.db). The source table trial_data is split into demographics and clinical_outcomes.
1. Creating the tables
CREATE TABLE demographics AS
SELECT
    "Patient ID" AS patient_id,
    Sex AS gender,
    Age AS age,
    "Treatment Group" AS treatment_group
FROM trial_data;

CREATE TABLE clinical_outcomes AS
SELECT
    "Patient ID" AS patient_id,
    "Baseline Score on House-Brackmann scale" AS baseline_score,
    "3-Month Score on House-Brackmann scale" AS month3_score,
    "Full Recovery in 3 Months" AS full_recovery
FROM trial_data;
The demographics table holds 494 rows.
2. Checking for missing scores
select count(*) as missing_records
from clinical_outcomes
where baseline_score is NULL or month3_score is NULL;
Result: 0. This check needs re-running after the fix described in section 4.
3. Patients and average age by group
select treatment_group,
count (patient_id) as total_patients,
round (avg (age), 1) as average_age
from demographics
group by treatment_group;
Treatment group
Patients
Average age
Acyclovir–Placebo
122
44.6
Acyclovir–Prednisolone
127
44.7
Placebo–Placebo
122
45.7
Prednisolone–Placebo
123
44.5
4. Average improvement by group (needs correction)
SELECT
    d.treatment_group,
    ROUND(AVG(c.baseline_score), 2) AS avg_baseline,
    ROUND(AVG(c.month3_score), 2) AS avg_month3,
    ROUND(AVG(c.baseline_score - c.month3_score), 2) AS avg_improvement
FROM demographics d
INNER JOIN clinical_outcomes c
    ON d.patient_id = c.patient_id
GROUP BY d.treatment_group
ORDER BY avg_improvement DESC;
Every group returned 0.0, 3.0 and -3.0. These are not valid findings. The score columns contain the column heading as text instead of each patient’s score, most likely because the quoted names in section 1 do not exactly match those in trial_data. Find the exact names with PRAGMA table_info(trial_data);, correct them, run DROP TABLE clinical_outcomes;, then create the table again.
5. Patients aged 30–60 with baseline score 4 or higher (needs correction)
SELECT
d.patient_id,
d.age,
d.gender,
c.baseline_score
FROM demographics d
JOIN clinical_outcomes c
on d.patient_id = c.patient_id
WHERE d. age BETWEEN 30 and 60
AND c. baseline_score >=4
The query returned 346 rows, but the score condition had no effect because baseline_score holds text. Re-run it after the fix.
6. Gender distribution by group
SELECT
treatment_group, gender,
count (patient_id) as patient_count
FROM demographics
group by treatment_group, gender;
Treatment group
Female
Male
Acyclovir–Placebo
56
66
Acyclovir–Prednisolone
62
65
Placebo–Placebo
65
57
Prednisolone–Placebo
55
68
7. Full recovery at 3 months
SELECT
full_recovery,
count (patient_id) as patient_count
FROM clinical_outcomes
group by full_recovery;
358 patients (72.5%) recovered fully and 136 (27.5%) did not.
8. Age range by group
SELECT
treatment_group,
min (age) as young,
max (age) as old
from demographics
group by treatment_group;
Treatment group
Youngest
Oldest
Acyclovir–Placebo
16
84
Acyclovir–Prednisolone
16
82
Placebo–Placebo
16
90
Prednisolone–Placebo
18
86
<img width="953" height="586" alt="Screenshot 2026-12-14 160454" src="https://github.com/user-attachments/assets/32c05865-828c-4c46-8f39-9f0878f48c84" />
