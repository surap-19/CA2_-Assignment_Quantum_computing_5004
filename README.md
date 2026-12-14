# Quantum Computing Fundamentals with Qiskit

A collection of hands-on quantum computing simulations built with **Qiskit** and **Qiskit Aer**, exploring single-qubit state geometry and multi-qubit quantum entanglement.

## Experiments Included

### 1. Single-Qubit State Preparation & Bloch Sphere Visualization
* **States Prepared:** Computational basis ($|0\rangle, |1\rangle$), Hadamard/X-basis ($|+\rangle, |-\rangle$), and Y-basis ($|+i\rangle$).
* **Analysis & Visualization:**
  * Circuit diagrams and statevector extractions.
  * 3D Bloch sphere coordinate mapping and axis identification.
  * Pauli operator expectation values ($\langle X \rangle, \langle Y \rangle, \langle Z \rangle$).
  * Z-basis measurement histograms (1,024 shots).

### 2. Multi-Qubit States: Product vs. Entangled Bell vs. Classical Mixture
* **States Compared:**
  * **Product State:** $(H \otimes I)|00\rangle = \frac{|00\rangle + |10\rangle}{\sqrt{2}}$
  * **Bell State (Entangled):** $\text{CNOT}(H \otimes I)|00\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$
  * **Incoherent Mixture:** Classical 50/50 statistical mix of $|00\rangle$ and $|11\rangle$
* **Analysis:**
  * Joint measurements in both the **ZZ** and **XX** bases to demonstrate quantum interference and distinguish true entanglement from classical correlation.
  * Side-by-side outcome distributions and marginal probability tables.

## Tech Stack & Dependencies
* Python 3.x
* `qiskit` & `qiskit-aer`
* `numpy`, `pandas`, `matplotlib`, `pylatexenc`

## Running the Notebooks
Open either notebook directly in **Google Colab** or a local **Jupyter** environment and run all cells sequentially.
