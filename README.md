
# 👕 FashionMNIST Classifier with PyTorch

This project demonstrates the use of a **fully connected neural network** for **image classification** on the **FashionMNIST dataset**. The implementation includes **data loading, model training, evaluation, saving/loading the model, and visualization of predictions** – all inside a Jupyter Notebook.

---

## 📌 Features

* Load and preprocess the **FashionMNIST dataset**
* Build a **neural network classifier** with PyTorch
* Train and evaluate the model with **CrossEntropyLoss**
* Use **SGD optimizer** for gradient updates
* Save and reload the trained model (`.pth`)
* Visualize dataset samples and predictions

---

## 📂 Project Structure

```
Fashion-Mnist-Classifier-Pytorch/
│── fashion_mnist_classifier.ipynb          # Jupyter Notebook version
│── requirements.txt                        # Dependencies
│── README.md                               # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/Fashion-Mnist-Classifier-Pytorch.git
cd Fashion-Mnist-Classifier-Pytorch

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

Open the notebook and run all cells:

```bash
jupyter notebook fashion_mnist_classifier.ipynb
```

The project will:

* Load the **FashionMNIST dataset**
* Train a neural network for 10 epochs
* Print **training loss and test accuracy**
* Save the model as `model.pth`
* Visualize sample images with predicted labels

---

## 📊 Example Output

```
Epoch 1
-------------------------------
loss: 2.303161 [    0/60000]
...
Test Error:
 Accuracy: 85.6%, Avg loss: 0.422511
```

Sample prediction:

```
Predicted: "Sneaker", Actual: "Sneaker"
```

---

## 🛠️ Tech Stack

* Python 3.8+
* PyTorch
* torchvision
* matplotlib, numpy

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | ML & Deep Learning | DevOps*

---
