# 🚗 Autonomous Driving Capstone Project

This project focuses on two key components of autonomous driving systems:

1. **Object Detection using Deep Learning (CNN)**
2. **Tesla Accident Data Analysis (Safety Insights)**

---

# 📌 Project Overview

The goal of this capstone project is to explore core technologies used in autonomous driving systems, including computer vision for object detection and data analysis for understanding real-world driving risks.

---

# 🧠 Part 1: Object Detection (Computer Vision)

## 🎯 Objective

To build a deep learning model capable of detecting vehicles in real-world driving images and predicting their locations using bounding boxes.

---

## 📁 Dataset & Preprocessing

* Dataset contains several thousand autonomous driving images
* A subset of **5000 images** was used due to computational constraints
* Each image includes bounding box annotations for vehicles

### Preprocessing Steps:

* Image normalization (scaled pixel values for stable training)
* Bounding box normalization (relative coordinates w.r.t image dimensions)
* Train-validation split for evaluation

---

## 🏗️ Model Architecture

A Convolutional Neural Network (CNN) was developed with dual outputs:

* 🚘 **Vehicle Classification** → Detect presence/type of vehicle
* 📦 **Bounding Box Regression** → Predict object location in image

The model was trained using multi-task learning to optimize both classification and localization simultaneously.

---

## 📊 Training Results

* Validation accuracy: **~66% (vehicle classification)**
* Model successfully learned to detect vehicles in most scenarios
* Performance decreases in complex or crowded environments

---

## 🔍 Key Insights

* Data normalization significantly improved training stability
* Bounding box regression is critical for spatial understanding
* CNNs are effective for basic object detection tasks but may require enhancement for real-time autonomy

---

## 🚀 Conclusion (Part 1)

The object detection model successfully demonstrates vehicle detection and localization using CNNs. This forms a foundational step toward real-time autonomous driving perception systems such as tracking and collision avoidance.

---

# 📊 Part 2: Tesla Accident Data Analysis

## 🎯 Objective

To analyze accident data related to autonomous driving systems in order to understand collision patterns, fatalities, and high-risk driving scenarios.

---

## 🔍 Key Findings

* Most fatalities involved **non-Tesla road users**, not Tesla drivers
* Collisions with other vehicles were the most frequent type of accident
* Cyclist and pedestrian incidents were less frequent but highly critical
* **24 incidents** involved fatalities of both Tesla occupants and cyclists/pedestrians
* Verified Autopilot-related deaths are rare but occur in severe edge cases

---

## ⚠️ Safety Insights

* Highlights importance of robust object detection systems
* Reinforces need for improved real-time decision-making in autonomous vehicles
* Edge-case scenarios remain a major challenge in self-driving systems

---

## 🏁 Conclusion (Part 2)

The analysis of Tesla accident data provides valuable insights into real-world risks in autonomous driving systems. It emphasizes the importance of advanced perception models to reduce accidents and improve road safety.

---

# 🧰 Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy / Pandas
* Matplotlib / Seaborn

---

# 📈 Overall Conclusion

This capstone project combines **computer vision and real-world data analysis** to explore autonomous driving systems. The object detection model provides foundational perception capabilities, while accident analysis highlights critical safety challenges in autonomous vehicle deployment.

---

# 🚀 Future Improvements

* Improve object detection using YOLO / Faster R-CNN
* Expand dataset for better generalization
* Real-time video-based detection pipeline