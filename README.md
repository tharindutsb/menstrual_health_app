# 🩺 Menstrual Health Checker App  

[![Flutter](https://img.shields.io/badge/Frontend-Flutter-blue)](https://flutter.dev/)  
[![Backend](https://img.shields.io/badge/Backend-Flask-green)](https://flask.palletsprojects.com/)  
[![Machine Learning](https://img.shields.io/badge/ML-RandomForest%20%7C%20LSTM-orange)]()  
[![License](https://img.shields.io/badge/License-MIT-lightgrey)]()  

An **AI-powered mobile app** that helps women monitor **menstrual health**, predict anomalies, and classify possible conditions using **Machine Learning**.  
Built with **Flutter (frontend)** and **Flask (backend)**.  

---

## ✨ Features  
- 🩸 **Condition Prediction** (Oligomenorrhea, Polymenorrhea, Menorrhagia, Amenorrhea, Intermenstrual bleeding)  
- 📊 **Cycle Anomaly Detection** with LSTM time-series analysis  
- 🔐 **Secure Flask Backend** for handling health data  
- 📱 **Flutter UI** for symptom input & visualization  
- 🤖 **ML Models**: Random Forest Classifier + LSTM  

---

## 🧠 Algorithms Used  
- **Random Forest Classifier** → Detects menstrual health conditions  
- **LSTM (Long Short-Term Memory)** → Predicts anomalies in cycle patterns  
- **MinMaxScaler** → Normalizes cycle data for ML input  

---

## 📂 Project Structure  
```
menstrual-health-checker/
│── backend/              # Flask + ML Backend
│   ├── app.py            # Flask API
│   ├── models/           # Trained ML models
│   ├── preprocessing/    # Data preprocessing scripts
│   └── requirements.txt  # Dependencies
│
│── frontend/             # Flutter App
│   ├── lib/              # Dart source files
│   ├── pubspec.yaml      # Flutter dependencies
│   └── assets/           # Images/icons
│
│── dataset/              # Training dataset (if included)
│── README.md             # Documentation
```

---

## ⚙️ Installation  

### 🔹 Backend (Flask + Python)  
```bash
cd backend
pip install -r requirements.txt
python app.py
```
Backend runs at: **http://127.0.0.1:5000/**  

### 🔹 Frontend (Flutter)  
```bash
cd frontend
flutter pub get
flutter run
```

---

## 🔌 API Endpoints  
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/predict-condition` | POST | Predicts menstrual health condition (Random Forest) |
| `/predict-cycle-anomaly` | POST | Detects irregular cycles (LSTM) |

📥 **Sample Request**  
```json
{
  "cycle_length": [28, 30, 27, 32, 29],
  "period_days": 5
}
```

📤 **Sample Response**  
```json
{
  "condition": "Oligomenorrhea",
  "anomaly": false
}
```

---

## 📸 Screenshots  
![alt text](image.png)

---

## 🔮 Future Enhancements  
- 🤖 AI chatbot for menstrual health advice  
- 🔄 Fertility & ovulation prediction  
- ⌚ Wearable device integration (Fitbit, Apple Health)  
- 🌍 Multilingual support (Sinhala, Tamil, English)  
- 🔐 End-to-End encryption & compliance with GDPR/PDPA  

---

## 👨‍💻 Author  
**T.S. Balasooriya**  
📌 Reg No: **21UG0906**  
🎓 Final Year Software Engineering Project – 2025  

---

