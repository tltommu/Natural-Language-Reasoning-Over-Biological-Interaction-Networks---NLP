## Natural Language Reasoning Over Biological Interaction Networks - NLP
---

# 🧠 Biological Interaction Consistency Challenge

## 📌 Overview

This project tackles a natural language reasoning challenge focused on determining whether biological interaction systems are **logically consistent**. Each problem describes a system of species (or entities) and rules governing their interactions. The objective is to decide whether a valid interaction network can exist that satisfies all constraints.

Unlike traditional graph problems, all inputs are provided as **unstructured natural language**, requiring both **text understanding** and **multi-step logical reasoning**.

---

## 🎯 Objective

For each problem instance:

* **possible (1)** → A valid interaction network exists
* **impossible (0)** → The constraints lead to a contradiction

---

## 🧩 Problem Characteristics

Each input describes:

* A set of entities (e.g., species, proteins)
* Interaction rules (who interacts with whom)
* Degree constraints (e.g., “each interacts with exactly 2 others”)
* Structural constraints (e.g., strongly connected, no cycles)
* Observed relationships (fixed interactions)

The task requires:

* Extracting structured constraints from text
* Reasoning about graph feasibility
* Detecting contradictions

---

## ⚙️ Approach

### 1. Initial Baseline

The first approach used simple heuristics:

* Extract number of entities
* Parse degree constraints
* Check global consistency (e.g., total in-degree = total out-degree)

This quickly identified obvious contradictions but failed on more complex cases.

---

### 2. Dataset Insight

Exploration revealed a **highly imbalanced dataset**:

* ~99% labeled **impossible (0)**
* ~1% labeled **possible (1)**

This shifted the strategy from general classification to:

> 🔍 **High-precision detection of rare valid systems**

---

### 3. Constraint Parsing

Regular expressions were used to extract:

* Out-degree and in-degree constraints
* Observed interactions
* Forbidden interactions

Example patterns:

* “interacts with exactly X”
* “preys on exactly X”
* “is targeted by exactly X”

---

### 4. Contradiction Detection

Implemented checks for:

* Direct conflicts (A interacts with B vs A does not interact with B)
* Forbidden mutual interactions
* Degree inconsistencies

---

### 5. Structural Reasoning

Key insight:

> Most valid systems follow strict structural patterns

The most important pattern identified:

### 🔁 Cycle System (1-in-1-out)

* Each node has:

  * out-degree = 1
  * in-degree = 1
* Graph must be strongly connected
* No mutual interactions

This corresponds to a **single directed cycle**, which guarantees feasibility if no contradictions exist.

---

### 6. Final Strategy

The final solver:

* Defaults to **impossible (0)**
* Only predicts **possible (1)** when:

  * Degree constraints are consistent
  * No contradictions exist
  * Strong structural pattern (cycle system) is detected

This ensures:

* Very low false positives
* Correct detection of rare valid cases

---

## 📊 Evaluation

The competition used a composite metric:

```
Score = 0.50 × Macro F1 + 0.30 × Balanced Accuracy + 0.20 × Normalized MCC
```

This rewards:

* Balanced performance across classes
* Correct handling of class imbalance

---

## 🏆 Results

* Successfully identified rare valid systems
* Maintained high accuracy on dominant class
* Achieved a **public score of 0.9293 and private score of 0.8909**

---

## 💡 Key Learnings

* Natural language can encode complex constraint systems that require structured reasoning
* Class imbalance fundamentally changes modeling strategy
* High precision is critical when detecting rare positive cases
* Structural patterns (e.g., cycles) are more reliable than surface-level keywords
* Iterative debugging with false positives/negatives is essential

---

## 🚀 Future Improvements

* Use LLMs for more robust constraint extraction
* Implement a full constraint solver (SAT/graph-based)
* Expand pattern detection beyond cycle systems
* Combine symbolic reasoning with neural models

---

## 📁 Project Structure

```
├── train.csv
├── test.csv
├── submission.csv
├── solver.py
└── README.md
```

---

## 🧪 Example

**Input (simplified):**

```
Each species preys on exactly 1 other.
Each species is preyed on by exactly 1 other.
The system is strongly connected.
No two species prey on each other.
```

**Output:**

```
possible (1)
```

---

## 📌 Conclusion

This project demonstrates how combining **natural language understanding**, **logical reasoning**, and **careful handling of class imbalance** can solve complex constraint-based problems. The final solution prioritizes precision and structural insight, leading to strong performance on a challenging reasoning benchmark.

---
