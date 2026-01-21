🩺 HF Smart Track: 24/7 Home Monitoring System for Heart Failure
HF Smart Track is a critical component of the EVEYES 360 ecosystem, designed for the continuous remote monitoring of Heart Failure (HF) patients. It focuses on the early detection of Edema by analyzing the inverse relationship between body weight and Bioelectrical Impedance Analysis (BIA).

🚀 The Core Logic: Edema Detection
The system monitors two vital parameters to predict potential heart failure decompensation:

Weight Gain (kg) 📈: Sudden increases usually indicate fluid retention.

BIA Decrease (Ohm Ω) 📉: Lower electrical resistance in the body indicates increased fluid volume.

🚨 Critical Alert: If weight increases while BIA decreases, the system triggers a "RISK: EDEMA!" alert.

✨ Key Features
Multilingual Support: Interface available in English, Turkish, and German.

Real-Time Trend Analysis: Dual-axis graphical visualization showing Weight and BIA trends over time.

Automated Doctor Reports: Generates a comprehensive PDF Report including the current trend chart and measurement history for immediate sharing with healthcare providers.

Legal & Persistent Data: Patient profiles (Name, Phone) and medical history are stored locally and persist across sessions.

Color-Coded Status Alerts: * Green: Status Stable.

Red: High Risk / Edema Alert.

🛠️ Technical Specifications
Backend: Python with SQLite for persistent local storage.

GUI: Mobile-responsive Tkinter architecture.

Visualization: Matplotlib for dual-axis biometric charting.

Reporting: ReportLab for dynamic PDF generation.

📋 How It Works
Patient Input: The patient enters their weight and BIA value daily using a home scale and BIA device.

AI Analysis: The system compares the new data with the last record to assess fluid status.

Biosonology Link (EVEYES 360 Integration): High-risk alerts can be synced with the hospital dashboard to adjust the patient's sound therapy (Makam) remotely to reduce cellular stress.

Doctor Communication: With one click, the patient generates a PDF and sends it to their cardiologist.

📜 Academic Significance
This system digitizes the traditional medical observation by providing 24/7 data continuity. In the context of the EVEYES 360 project, it represents the "Home Healing" phase, extending the Seljuk "Darüşşifa" (Healing House) philosophy into the patient's own living space through modern sensor technology.
