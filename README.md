# 🧠 Brain Tumor Segmentation and Classification Using Deep Learning

This repository presents my MSc Data Science dissertation project, which focuses on applying deep learning techniques for brain tumor segmentation and classification from MRI data.

## 🩺 Overview
- Implemented **3D SegResNet** for tumor segmentation.
- Trained **2D ResNet50** for glioma classification using transfer learning.
- Used the **BraTS 2020** dataset with four MRI modalities (T1, T1CE, T2, FLAIR).
- Applied preprocessing, normalization, cropping, and data augmentation for robust performance.
- Evaluated models using **Dice coefficient**, **accuracy**, and **confusion matrix**.

## 🧩 Methodology
1. **Data Preparation** – Image normalization, cropping, and augmentation  
2. **Segmentation Model** – 3D SegResNet implemented in MONAI  
3. **Classification Model** – 2D ResNet50 trained on segmented regions  
4. **Evaluation Metrics** – Dice coefficient for segmentation; accuracy for classification

## 🧰 Tools & Frameworks
Python · PyTorch · MONAI · NumPy · Pandas · Matplotlib · Google Colab

## 📊 Results
- Achieved strong segmentation accuracy across tumor subregions.
- Demonstrated potential of CNNs for automated diagnostic support in MRI analysis.

## 📂 Dataset
**BraTS 2020 Challenge Dataset** — available at [https://www.med.upenn.edu/cbica/brats2020/data.html](https://www.med.upenn.edu/cbica/brats2020/data.html)

> ⚠️ Dataset and trained models are not included due to size and licensing constraints.

## 🚀 Future Work
- Integrate 3D CNN architectures for end-to-end tumor detection.
- Explore multimodal fusion with genomics and radiomics data.
- Improve explainability with Grad-CAM and attention visualization.

---

📍 *Manchester, UK*  
👤 [Waj (Wajahad Ali)](https://www.linkedin.com/in/wajahadalee)  
🔗 [GitHub Profile](https://github.com/wajahadalee)
