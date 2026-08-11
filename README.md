# 📧 Email Spam Detection

## 📌 Project Overview

This is a Data Science and Machine Learning project that detects whether a given email or text message is **Spam** or **Not Spam (Ham)**.

The project uses Natural Language Processing (NLP) techniques to preprocess text messages and Machine Learning classification algorithms to identify spam messages.

The project was developed using Python and Google Colab.

---

## 🎯 Objective

The main objective of this project is to build a system that can automatically classify a message into two categories:

- **Spam** – unwanted or fraudulent messages
- **Ham** – legitimate messages

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Natural Language Processing (NLP)
- TF-IDF

---

## 📂 Dataset

The project uses an SMS Spam dataset containing messages labeled as:

- `ham` – legitimate message
- `spam` – spam message

The dataset is loaded and processed before training the Machine Learning models.

Duplicate messages are removed during data preprocessing.

---

## 🔄 Project Workflow

The project follows these steps:

1. Data Collection
2. Data Loading
3. Data Cleaning
4. Duplicate Removal
5. Exploratory Data Analysis
6. Data Visualization
7. Text Preprocessing
8. Tokenization
9. Stop Word Removal
10. Stemming using Porter Stemmer
11. TF-IDF Feature Extraction
12. Train-Test Split
13. Machine Learning Model Training
14. Model Evaluation
15. Model Comparison
16. Spam Message Prediction

---

## 🧹 Data Preprocessing

The text data is processed before applying Machine Learning algorithms.

The preprocessing includes:

- Converting text into lowercase
- Tokenization
- Removing non-alphanumeric words
- Removing English stop words
- Applying Porter Stemming

This helps convert raw text into a cleaner format suitable for Machine Learning.

---

## 🤖 Machine Learning Models

The project trains and compares multiple classification algorithms.

### 1. Multinomial Naive Bayes

A classification algorithm commonly used for text classification problems.

### 2. Logistic Regression

A classification algorithm used to predict whether a message belongs to the spam or ham category.

### 3. Support Vector Machine (SVM)

A linear classification model used for separating spam and legitimate messages.

### 4. Random Forest

An ensemble Machine Learning algorithm used to compare its performance with the other classification models.

---

## 🔢 Feature Extraction

The project uses **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert text messages into numerical features.

These numerical features are then provided to the Machine Learning models for training and prediction.

---

## 📊 Model Evaluation

The trained models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

The models are compared to determine their performance on the spam detection task.

---

## 📈 Data Analysis and Visualization

The project performs Exploratory Data Analysis (EDA) to understand the dataset.

Visualizations are used to analyze:

- Spam and Ham message distribution
- Message characteristics
- Model performance
- Model accuracy comparison

---

## 🔍 Spam Detection

After training the models, the best-performing model is selected for prediction.

The user can enter a message through the terminal, and the system predicts whether the message is:

```text
SPAM MESSAGE
```

or

```text
NOT SPAM MESSAGE
```

The system can be used to test multiple messages.

---

## ▶️ How to Run

### Google Colab

1. Open `Email_Spam_Detection.ipynb` in Google Colab.
2. Run the notebook cells sequentially.
3. Allow the required NLTK resources to download.
4. Complete the data preprocessing and model training.
5. Enter a message when prompted by the program.
6. View the predicted result.

### Local Python Environment

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn
```

Then open the notebook using Jupyter Notebook, JupyterLab, or Google Colab.

---

## 📁 Project Structure

```text
Email-Spam-Detection/
│
├── Email_Spam_Detection.ipynb
└── README.md
```

---

## 💡 Key Concepts

This project demonstrates the following Data Science concepts:

- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Natural Language Processing
- Text Preprocessing
- Tokenization
- Stop Word Removal
- Stemming
- TF-IDF
- Machine Learning Classification
- Model Comparison
- Model Evaluation
- Prediction

---

## 🚀 Future Improvements

Some possible improvements for this project are:

- Create a web interface using Streamlit or Flask
- Deploy the model as a web application
- Perform hyperparameter tuning
- Experiment with additional NLP techniques
- Add more Machine Learning models
- Integrate the system with real-time email data

---

## 📌 Project Type

**Data Science | Machine Learning | NLP | Text Classification**

---

## 👨‍💻 Developed Using

**Python & Google Colab**
