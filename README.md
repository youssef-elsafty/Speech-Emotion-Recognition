# 🎙️ Speech Emotion Recognition
---
A machine learning and signal processing project that detects human emotions from speech audio. This system analyzes recorded or streamed speech, extracts meaningful audio features, and classifies the emotional state of the speaker. Applications range from human-computer interaction to customer service analytics and mental health monitoring.

---

## 📋 Dataset / Input Overview

* **Input:** `.wav` speech clips whose file names carry the emotion code (for example `03-01-05-...wav`).
* **Labels (8):** neutral, calm, happy, sad, angry, fearful, disgust, surprised.
* **Features:** 40 MFCCs, chroma, zero crossing rate, spectral contrast and tonnetz, extracted with Librosa after adding light noise.

The audio files are not included in this repository.

---

## 🚀 Features

* **Audio Feature Extraction** with Librosa
* **Emotion Classification** into eight emotions
* **Model Comparison** between four classic classifiers
* **Data Visualization** of features and results

---

## 🛠️ Tools and Libraries

* **Programming Language:** Python
* **Audio Processing:** Librosa
* **Machine Learning:** Scikit-learn
* **Visualization:** Matplotlib, Seaborn
* **Notebook Environment:** Jupyter Notebook

---

## 📈 Methodology

1. Read the emotion label from each file name.
2. Extract the audio features, with noise added as augmentation.
3. Scale the features and split the data into training and test sets.
4. Train Random Forest, linear SVM, KNN and Naive Bayes, then compare them.

---

## 🎯 Usage

### Clone the repository:

```bash
git clone https://github.com/youssef-elsafty/Speech-Emotion-Recognition.git
cd Speech-Emotion-Recognition
```

### Install dependencies:

```bash
pip install -r requirements.txt
```

### Run the notebook:

```bash
jupyter notebook "Speech_Project_(Emotion_Analysis_from_Speech).ipynb"
```

Set `DATA_PATH` in the notebook to the folder that holds your audio files.

---

## 📊 Results

Accuracy on the 288 test clips (eight classes, so random guessing gives about 12.5%):

| Model | Accuracy |
|---|---|
| **Random Forest** | **56.9%** |
| SVM (linear) | 54.2% |
| KNN | 47.6% |
| Naive Bayes | 37.9% |

Anger, calm and surprise are the easiest to recognise. Neutral, happy and sad are the hardest, and are the first thing to improve.

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork, open issues, or submit pull requests.

---

## 👥 Team

This was a team project by:

- Youssef Elsafty ([@youssef-elsafty](https://github.com/youssef-elsafty))
- Abdelrahman Sami ([@abdelrahman-abozarifa04](https://github.com/abdelrahman-abozarifa04))
- Ahmed Elshafei
- Abdelrahman Ahmed ([@Abdelrahman5ames](https://github.com/Abdelrahman5ames))

## 📧 Contact

**Youssef Elsafty**

* GitHub: [@youssef-elsafty](https://github.com/youssef-elsafty)
* Email: [youssef.esafty5678@gmail.com](mailto:youssef.esafty5678@gmail.com)

---

## ⭐ Acknowledgements

Thanks to the open-source community for tools like Librosa and Scikit-learn that make speech analysis accessible.

---


