# 🔐 Secure Distributed Machine Learning with Data Poisoning Detection

## 📌 Overview

This project simulates a distributed machine learning system and demonstrates how data poisoning attacks can degrade model performance. It implements anomaly detection to identify and remove corrupted data before training, improving model reliability.

---

## 🚀 Key Features

* Distributed architecture with central server and multiple worker nodes
* Dataset partitioning and distributed training simulation
* Data poisoning detection using Isolation Forest
* Accuracy comparison between baseline and secured models
* Visualization of performance improvements

---

## 🧠 Problem Statement

In distributed machine learning systems, malicious or corrupted data from worker nodes can significantly impact model performance. Detecting and mitigating such data is critical for ensuring trustworthy AI systems.

---

## ⚙️ Solution Approach

1. Split dataset across multiple worker nodes
2. Train baseline model (SVM)
3. Detect anomalies using Isolation Forest
4. Remove poisoned data
5. Retrain model and compare performance

---

## 📊 Results

| Model               | Accuracy |
| ------------------- | -------- |
| SVM (Poisoned Data) | 19%      |
| Basic DML           | 51%      |
| Semi-DML            | 59%      |

---

## 🏗️ Project Structure

```
src/
 ├── server/
 ├── workers/
 ├── models/
 └── utils/
```

---

## 🛠️ Tech Stack

* Python
* Scikit-learn
* Pandas
* NumPy

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
python run.py
```

---

## 📌 Future Improvements

* API-based communication using Flask
* Real-time distributed node simulation
* Advanced attack simulations (label flipping, adversarial data)
* Integration with federated learning frameworks

---
