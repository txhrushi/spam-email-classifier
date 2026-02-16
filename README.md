# Spam Email Classifier

A machine learning-based spam email classifier using Naive Bayes algorithm to detect spam emails with high accuracy.

## 📌 Project Overview

This project implements an email spam classifier using:
- **Naive Bayes Algorithm** for classification
- **TF-IDF Vectorization** for feature extraction
- **Scikit-learn** for machine learning implementation

## ✨ Features

- Text classification using TF-IDF vectorization
- Multinomial Naive Bayes classifier
- Model training and evaluation with metrics
- Save/load trained models
- Interactive email testing interface

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Steps

1. Clone the repository:
```bash
git clone https://github.com/txhrushi/spam-email-classifier.git
cd spam-email-classifier
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 📊 Usage

### Train the Model
```bash
python train_model.py
```

### Test the Classifier
```bash
python test_classifier.py
```

## 📁 Project Structure

```
spam-email-classifier/
├── spam_classifier.py      # Main classifier class
├── train_model.py          # Training script
├── test_classifier.py      # Testing script
├── requirements.txt        # Dependencies
├── .gitignore             # Git ignore file
└── README.md              # Documentation
```

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning algorithms
- **TF-IDF Vectorizer** - Text feature extraction
- **Naive Bayes** - Classification algorithm

## 📈 Model Performance

The model uses:
- **Algorithm**: Multinomial Naive Bayes
- **Feature Extraction**: TF-IDF with 3000 max features
- **Evaluation Metrics**: Accuracy, Precision, Recall, F1-Score

## 💡 How It Works

1. **Data Preprocessing**: Email text is cleaned and processed
2. **Feature Extraction**: TF-IDF converts text to numerical features
3. **Model Training**: Naive Bayes learns from labeled spam/non-spam emails
4. **Prediction**: New emails are classified with probability scores

## 📝 Example

```python
from spam_classifier import SpamEmailClassifier

# Initialize classifier
classifier = SpamEmailClassifier()

# Train model
classifier.train(emails, labels)

# Predict
email = "Win free money now! Click here!"
prediction, probability = classifier.predict(email)
print(f"Result: {'SPAM' if prediction == 1 else 'NOT SPAM'}")
```

## 🎓 Educational Purpose

This project was created as part of the **Codec Technologies AI Internship Program** to demonstrate:
- Machine Learning classification techniques
- Natural Language Processing basics
- Python programming for AI applications

## 📄 License

MIT License

## 👤 Author

**Hrushikesh Bidgar**
- GitHub: [@txhrushi](https://github.com/txhrushi)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

**Note**: This is an educational project. For production use, consider using larger datasets and more sophisticated models.
