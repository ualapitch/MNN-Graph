# MNN-Graph: Single-cell RNA-seq Integration

## Project overview

This project focuses on developing and evaluating a graph-based method for batch correction in single-cell RNA-seq data.

Six human pancreas datasets are used to compare three integration approaches: **BBKNN, Harmony, and the proposed MNN-Graph**.

## Dataset and biological context

The combined dataset contains single-cell RNA-seq data from human pancreatic tissue and pancreatic islets. It includes different cell populations, such as alpha, beta, delta, PP, acinar and ductal cells.

The datasets were generated using different experimental technologies and protocols. They also include samples from healthy donors and patients with type 2 diabetes.

This dataset was selected because its biological diversity and technical heterogeneity make it suitable for evaluating batch correction methods. It allows us to investigate whether integration methods can reduce technical differences while preserving cell-type structure.

The original cell-type annotations are used as biological labels for evaluating integration quality.

Dataset was obtained from Luecken, M.D., Büttner, M., Chaichoompu, K. et al. Benchmarking atlas-level data integration in single-cell genomics. Nat Methods 19, 41–50 (2022). https://doi.org/10.1038/s41592-021-01336-8
Dataset link: https://figshare.com/ndownloader/files/24539828

## Method

The analysis includes:

1. Loading and inspecting the combined AnnData dataset.
2. Calculating basic quality control metrics.
3. Selecting highly variable genes and performing PCA.
4. Evaluating batch effects before correction.
5. Applying BBKNN and Harmony.
6. Developing a custom MNN-Graph based on intra-batch kNN and inter-batch mutual nearest neighbors.
7. Comparing integration methods using UMAP, Leiden clustering and quantitative metrics.

The proposed MNN-Graph uses adaptive edge weights based on local cell densities. Its main parameters control the number of intra-batch neighbors, the number of MNN neighbors and the weight of inter-batch connections.

## Evaluation

The methods are compared using the following metrics:

- **Graph iLISI and kBET** — batch mixing.
- **Graph cLISI and Graph Connectivity** — preservation of cell-type structure.
- **ARI and NMI** — agreement between Leiden clusters and known cell-type annotations.

## Results

BBKNN and Harmony showed better batch mixing than the current MNN-Graph implementation.

MNN-Graph preserved cell-type separation reasonably well but showed weaker batch correction performance. Further optimization of inter-batch edge weights and graph construction is needed.

## Reproducibility

The analysis was performed in Python using Scanpy, BBKNN, scIB-metrics, NumPy, Pandas, SciPy and scikit-learn.

To reproduce the analysis:

1. Install the packages listed in `requirements.txt`.
2. Download `human_pancreas_norm_complexBatch.h5ad` using the provided Google Drive link.
3. Run `mnngraph.ipynb` from top to bottom.

Large datasets are not stored in this repository.
