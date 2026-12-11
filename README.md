# sars-cov2-mpro-docking
molecular docking of sars cov 2 main protease to ligands and drug
# SARS-CoV-2 Main Protease (, PDB ID: `9MVP`) Molecular Docking & Structural Analysis

This project presents a virtual screening and post-docking structural validation workflow evaluating 10 natural phytochemicals alongside the reference antiviral drug Nirmatrelvir (PubChem CID: `155903259`) against the SARS-CoV-2 Main Protease ($\text{M}^{\text{pro}}$, crystal structure `9MVP`, resolution `2.35 Å`, co-crystallized with inhibitor AVI-4516).

## Workflow Overview

* **Receptor Preparation (PyMOL):** Downloaded `9MVP` from RCSB PDB and cleaned the structure by removing water/solvent, bound organic ligands/cofactors, extra chains, and hydrogens (and adding hydrogens where appropriate) so docking focused cleanly on the target binding pocket around catalytic residues `His41` and `Cys145`.


* **Ligand Preparation & Minimization (PyRx / Open Babel):** Imported 10 phytochemical candidates (Withaferin A, Hesperidin, Apigenin, Rutin, Baicalein, Luteolin, Kaempferol, EGCG, Quercetin, and Curcumin) and the positive control Nirmatrelvir in SDF format, performed energy minimization (UFF), and converted ligands into `.pdbqt` format.


* **Molecular Docking (AutoDock Vina via PyRx):** Docked all 11 compounds against the prepared `9MVP` macromolecule using a `25.0 × 25.0 × 25.0 Å` grid box centered at `X = -16.8294`, `Y = -26.210`, `Z = 17.3329`, generating 99 total poses (9 poses per ligand across `Mode 0` to `Mode 8`).


* **Filtering, Complex Generation & 3D Inspection:** Ranked candidates using their optimal per-ligand pose (`Mode 0`) by most negative binding affinity (`kcal/mol`), prepared individual protein–ligand complex `.pdb` files for top hits, and inspected 3D poses using RCSB PDB Mol* 3D Viewer.



## Key Screening Highlights (`Mode 0` Top Performers)

* **Hesperidin (`CID 10621`):** `-7.9 kcal/mol` (`Mode 0`)


* **Baicalein (`CID 5281605`):** `-7.8 kcal/mol` (`Mode 0`)


* **Luteolin (`CID 5280445`):** `-7.5 kcal/mol` (`Mode 0`)


* **Apigenin (`CID 5280443`) & Curcumin (`CID 969516`):** Tied at `-7.4 kcal/mol` (`Mode 0`)


* **Reference Benchmark — Nirmatrelvir (`CID 155903259`):** `-6.3 kcal/mol` (`Mode 0`)



## Tools & Formats Used

* **PyMOL:** Receptor cleaning and complex `.pdb` preparation


* **PyRx (AutoDock Vina & Open Babel):** Ligand energy minimization, `.pdbqt` conversion, grid-based virtual screening, and pose scoring


* **RCSB PDB Mol* 3D Viewer / PLIP:** 3D structural visualization and non-covalent interaction profiling



---

