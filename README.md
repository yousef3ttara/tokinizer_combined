# Understanding Tokenizers: A Simple Guide

This document explains the core concepts behind the `tokenizer_combined.ipynb` notebook and the main purpose of tokenization in Natural Language Processing (NLP), in a clear and simple way without unnecessary complexity.

---

## 🎯 What is the Goal of This Code?

The main goal is to demonstrate **how a computer understands human text**.

Computers and AI models do not read words the way humans do. Their native language consists entirely of **numbers**. Therefore, we need an intermediate tool that converts text into numerical representations.

This tool is called a **Tokenizer**.

---

## 🧠 The General Concept

Imagine giving a baby a whole apple. The baby cannot eat it at once, so you cut it into smaller pieces first.

The same concept applies to AI systems:

1. **The Full Text (The Apple):**  
   The sentence or prompt we provide.

2. **Tokens (The Small Pieces):**  
   The sentence is split into smaller units such as words or subwords.

3. **Token IDs (The Numbers):**  
   Each token receives a unique numerical ID so the computer can process it.

---

## 💻 Code Walkthrough

In the notebook, this process is demonstrated using **two different tokenizers** from the Hugging Face library:

- `bert-base-uncased`
- `gpt2`

This shows that different AI models may split the same sentence differently depending on their training method and vocabulary.

---

### 1. Loading the Tokenizers

```python
tokenizer_bert = AutoTokenizer.from_pretrained("bert-base-uncased")
tokenizer_gpt2 = AutoTokenizer.from_pretrained("gpt2")
