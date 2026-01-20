
# 🧩 Kakurasu Puzzle Solver

A logic-based grid puzzle implementation and solver. **Kakurasu** is a mathematical puzzle where the goal is to find which cells in a grid should be "active" based on specific row and column sum targets.

## 📜 How it Works (Rules)

* Each row and column has a target sum indicated at the edge of the grid.
* The value of a cell is determined by its position:
* The 1st cell in a row/column has a value of **1**.
* The 2nd cell has a value of **2**.
* The -th cell has a value of **n**.


* The goal is to select cells such that the sum of their positional values matches the target for that specific row and column.

---

## 🛠️ Features

* **Grid Generation:** Support for various grid sizes (e.g., , ).
* **Logic Engine:** Implements [Insert Method, e.g., Backtracking, Constraint Satisfaction, or ILP] to find the unique solution.
* **Validation:** Real-time checking of row and column sums.
* **Interactive Mode:** (If applicable) Playable via the terminal or a GUI.

## 🚀 Getting Started

### Prerequisites

* Python 3.x
* (Optional) `numpy` for matrix operations

### Installation

```bash
git clone https://github.com/your-username/kakurasu-puzzle.git
cd kakurasu-puzzle
python main.py

```

---

## 🔬 Computational Logic


1. **Search Algorithms:** Efficiency of recursive backtracking in grid-based logic.
2. **Constraint Programming:** Treating the puzzle as a system of linear equations where .
3. **Complexity:** Analyzing the search space as the grid size increases ().

---

## 👨‍💻 Author

**Thushan Amarasinghege**

* PhD Candidate at Laurentian University
* Graduate Teaching Assistant
* [LinkedIn Profile](https://www.google.com/search?q=https://www.linkedin.com/in/thushan-amarasinghege-a56b9432b/)

