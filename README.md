# 👁️ RetailEye — AI-Powered Employee Behavior & Performance Evaluation System

**RetailEye** is an end-to-end intelligent system designed to monitor employee behavior while interacting with customers inside clothing stores and automatically evaluate their performance on a daily, weekly, and monthly basis.

Developed as a Graduation Project at **Al-Sham Private University – Faculty of Informatics Engineering** by **Haidar Wannous** (2025), the system combines **Computer Vision**, **Fuzzy Logic**, a **Laravel RESTful Backend**, and a cross-platform **Flutter** web/mobile application to support data-driven management decisions.

---

## 🧠 End-to-End AI & Computer Vision Pipeline

RetailEye processes store surveillance feeds through a multi-stage pipeline built on field-studied retail service rules:
1. **Person Detection:** Real-time detection of individuals using **YOLOv7**.
2. **Multi-Object Tracking:** Continuous trajectory tracking across frames using the **SORT** algorithm.
3. **Staff vs. Customer Classification:** Facial feature recognition using **dlib** to distinguish employees from shoppers and prevent multi-employee crowding on a single customer.
4. **Hybrid Zone Detection (Fitting Room & Cashier):** Combines a custom-trained **YOLOv7** model with **Template Matching** for reliable spatial zone detection.
5. **Behavioral Rule Engine:** Automatically awards or deducts points based on service milestones (greeting timing, non-intrusive browsing time, fitting room assistance, and cashier accompaniment).
6. **Fuzzy Logic Expert System:** Feeds accumulated behavioral points into a Python **Fuzzy Logic** engine to generate fair daily, weekly, and monthly performance scores.

---

## 🔬 Model Training, Experiments & Engineering Solutions

To detect store-specific zones (*Cashier* and *Fitting Room*), a custom **YOLOv7** model was trained and rigorously evaluated:

* **Data Preprocessing & Augmentation:** Expanded the custom dataset from **725 images to 1,702 images** using resizing, flipping, rotation, and brightness adjustments to improve generalization.
* **Hyperparameter Tuning:** Fine-tuned YOLOv7 training parameters, specifically adjusting the initial learning rate (`lr0 = 0.006`) and IoU training threshold (`iou_t = 0.65`).
* **Evaluation & Hybrid Optimization:** Post-training evaluation yielded a peak **F1-Score of 0.64 (at 0.120 confidence)** due to visual similarity and dataset size constraints. Rather than relying solely on deep learning, I leveraged the static positioning of store cameras and integrated **Template Matching** as a lightweight, high-precision supporting layer alongside YOLOv7.

| YOLOv7 Hyperparameter Tuning | F1-Score Evaluation Curve |
| :---: | :---: |
| <img src="./hyperparameters.jpg" width="400"> | <img src="./f1_curve.jpg" width="400"> |

---

## 👥 User Roles & Permissions

* **Admin:** Manages companies, branches, and employees, and monitors system-wide statistics and real-time camera feeds.
* **Manager:** Views branch-specific employee records, performance points, and evaluation analytics.
* **Supervisor:** Monitors data and evaluations for staff under their direct supervision.
* **Employee:** Tracks personal points, performance ratings, notifications, and statistics.

---

## 🛠️ Tech Stack

| Domain | Tools & Frameworks |
| :--- | :--- |
| **Programming Languages** | Python, Dart, PHP, SQL |
| **AI & Computer Vision** | YOLOv7, SORT, dlib, Fuzzy Logic, Template Matching |
| **Frontend (Web & Mobile)** | Flutter Framework |
| **Backend & REST API** | Laravel Framework |
| **Database** | MySQL |
| **Training & Annotation** | Google Colab, Roboflow |

---

## 📸 System Interface Screenshots

### 1. Authentication & Admin Dashboard

| Login Screen | Admin Home & Real-Time Camera |
| :---: | :---: |
| <img src="./login.jpg" width="400"> | <img src="./admin_home.jpg" width="400"> |

### 2. Employee Management & Performance Analytics

| Employees Data Table | Performance Points & Statistics |
| :---: | :---: |
| <img src="./employees_table.jpg" width="400"> | <img src="./statistics.jpg" width="400"> |

---

## 🧪 System Verification
* **Black Box Testing:** Verified end-to-end UI workflows, employee CRUD operations, role permissions, and statistical dashboards.
* **White Box Testing:** Validated real-time API communication ensuring behavioral points calculated by the Python AI engine are accurately transmitted and stored in the Laravel MySQL database.

---
🎓 **Graduation Project** — Prepared by **Haidar Wannous** | **Al-Sham Private University** (2025)
