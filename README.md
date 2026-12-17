# Resume / Candidate Screening System

**Future Interns | Machine Learning Internship | Task 3 (FUTURE_ML_03)**

## Objective
Build a machine learning based system that screens and ranks resumes for a given job role, and identifies the skill gaps of each candidate.

## Dataset
Resume Dataset by Snehaan Bhawal (Kaggle): https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

- Resumes in text form with a job category label
- Duplicate and empty resumes were removed before processing

## Approach
1. **Text cleaning:** lowercase, removal of URLs, emails, phone numbers and special characters (C++ and C# retained), stopword removal
2. **Skill extraction:** dictionary based matching of technical and business skills
3. **Vectorization:** TF-IDF with unigrams and bigrams
4. **Matching:** cosine similarity between each resume and the job description
5. **Scoring:** Final Score = 60% text similarity + 40% skill match
6. **Ranking:** top candidates for each job role
7. **Skill gap:** skills required in the job description but missing in the resume

## Job Roles Tested
- Data Analyst
- ML Engineer
- HR Executive

## Visualizations

### Resumes per Category
![Category Distribution](category_distribution.png)

### Top 10 Candidates for Data Analyst
![Top 10 Ranking](top_10_ranking.png)

## Output
- Top 10 ranked candidates for every job role
- Matched skills and missing skills for each candidate
- Results saved in `resume_ranking_results.csv`

## Tools and Libraries
Python, Jupyter Notebook, Pandas, NumPy, NLTK, Scikit-learn, Matplotlib, Seaborn

## Repository Structure
- `FUTURE_ML_03_Resume_Screening.ipynb`: main notebook
- `resume_ranking_results.csv`: ranking output
- `category_distribution.png`, `top10_ranking.png`: visualizations
- `README.md`: project documentation

## How to Run
1. Download the dataset from the Kaggle link above and place `Resume.csv` in the same folder as the notebook
2. Install the libraries: pandas, numpy, nltk, scikit-learn, matplotlib, seaborn
3. Open the notebook and run all cells in order

## Key Learnings
- Cleaning unstructured resume text for NLP
- Using TF-IDF and cosine similarity for document matching
- Combining semantic similarity with rule based skill matching for more reliable ranking
- Converting model output into business-friendly insights such as skill gaps

## Future Improvements
- Use spaCy PhraseMatcher for better skill extraction
- Use BERT / sentence embeddings for deeper semantic matching
- Build a Streamlit app where recruiters can upload a JD and view rankings

## Author
**Uma**
BSc Data Science, Manonmaniam Sundaranar University
GitHub: [umaselvi26](https://github.com/umaselvi26)

*Internship: Future Interns, Machine Learning Track*
