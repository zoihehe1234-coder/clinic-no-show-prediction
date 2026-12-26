# Clinic No-Show Prediction

Predicts whether a patient will miss a clinic appointment, so the clinic can call or remind them.

## Flow
Website (Google AI Studio) > n8n AI Agent > MCP > FastAPI > ML model

## Tech stack
Python, scikit-learn, FastAPI, ngrok, n8n (MCP Server and Client), Google AI Studio

## Model (Logistic Regression)
- Accuracy: 72.9%
- ROC-AUC: 0.769
- Recall: 50.9%

## Data
8,000 synthetic appointments, no-show rate 37.2%

## Run
1. Run the notebook in Google Colab
2. Import both workflows into n8n, set credentials and publish
3. Set the n8n Chat URL in the website

Demo project with synthetic data, not for real clinical use.
