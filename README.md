# Customer Churn Prediction -(ANN)

This repository contains an end-to-end machine learning pipeline to predict customer churn using **TensorFlow**, **Scikit-Learn**, and **Streamlit**.
LINK: https://dcs77niw6raqx9mn8hmhgs.streamlit.app/

---

###  Tech Stack
* **Preprocessing:** `Scikit-Learn` (StandardScaler, OneHotEncoder)
* **Model:** `TensorFlow / Keras` (Deep Neural Network)
* **Deployment:** `Streamlit` (Web Dashboard)

---

###  Installation & Usage

1. **Install Dependencies:**
   ```bash
   pip install tensorflow scikit-learn streamlit pandas numpy
   ```

2. **Run the Application:**
   ```bash
   streamlit run app.py
   ```

---

### Pipeline Workflow
1.  **Transformation:** Raw data is scaled and encoded via Scikit-Learn to ensure feature consistency.
2.  **Modeling:** A Keras Sequential model classifies users based on behavioral patterns.
3.  **Deployment:** The Streamlit app loads the saved artifacts to provide instant churn probability scores for new data.
