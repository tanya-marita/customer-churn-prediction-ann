# Customer Churn Prediction Using Artificial Neural Networks (ANN)

## Project Overview

This project focuses on predicting customer churn using an Artificial Neural Network (ANN). Customer churn refers to customers discontinuing their services or subscriptions with a company.

The objective is to identify customers who are likely to leave, allowing businesses to take proactive customer retention measures.

## Dataset

**IBM Telco Customer Churn Dataset**

The dataset contains customer demographic information, service details, contract information and billing details.

Dataset source: [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Google Colab

## Project Workflow

1. Dataset Collection
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Missing Value Handling
5. Categorical Feature Encoding
6. Numerical Feature Scaling
7. Training, Validation and Testing Split
8. ANN Model Development
9. Model Training and Optimization
10. Model Evaluation
11. Customer Churn Prediction

## ANN Architecture

- Input Layer
- Hidden Layer 1: 64 neurons (ReLU)
- Hidden Layer 2: 32 neurons (ReLU)
- Dropout Layer: 0.3
- Output Layer: 1 neuron (Sigmoid)

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion Matrix

## Project Structure

```text
customer-churn-prediction-ann/
│
├── Customer_Churn_ANN.ipynb
├── README.md
├── requirements.txt
├── dataset/
└── models/
```

## How to Run

1. Clone this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Download the dataset from the Kaggle source provided above.
4. Upload the dataset to the notebook environment.
5. Execute the notebook cells sequentially.

## Project Objective

To develop a Deep Learning-based customer churn prediction model that helps businesses identify potential churners and improve customer retention strategies.

## Future Improvements

- Compare ANN with traditional machine learning algorithms.
- Experiment with different ANN architectures.
- Improve model performance through hyperparameter tuning.
- Develop an interactive Streamlit application.

## License

This project is intended for educational and academic purposes.
