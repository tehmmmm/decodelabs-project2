# Project 2: Data Classification Using AI

## Overview

This project demonstrates data classification using Artificial Intelligence and Machine Learning. The K-Nearest Neighbors (KNN) algorithm is used to classify flowers from the Iris dataset.

## Dataset

The Iris dataset contains:

- 150 flower samples
- 4 features
- 3 flower classes

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Classes

- Setosa
- Versicolor
- Virginica

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Algorithm

### K-Nearest Neighbors (KNN)

KNN classifies a data point based on the classes of its nearest neighboring data points.

## Project Workflow

1. Load the Iris dataset
2. Apply feature scaling using StandardScaler
3. Split the dataset into training and testing data
4. Test different K values from 1 to 20
5. Select the best K based on accuracy
6. Train the final KNN model
7. Generate predictions
8. Evaluate the model using:
   - Accuracy
   - Precision
   - Recall
   - F1 Score
9. Generate a confusion matrix
10. Generate a classification report

## Visualizations

### KNN Elbow Curve

The elbow curve shows the accuracy for different K values and helps select the best K.

### Confusion Matrix

The confusion matrix shows the actual and predicted classes of the Iris flowers.

## IPO Framework

**Input:**
Iris dataset + feature scaling

**Process:**
Train-Test Split + KNN + Best K Selection

**Output:**
Predictions + Confusion Matrix + Evaluation Metrics

## How to Run

Clone the repository and run:

```bash
python classification.py
