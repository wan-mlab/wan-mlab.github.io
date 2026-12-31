---
title: "Wan Lab - Research"
layout: research
sitemap: false
permalink: /research/
---

# Wan Lab Research Focus

### Single Cell Analysis
As one of the most essential and far-reaching technologies in recent decades, single-cell sequencing has been selected as “Method of the Year” by Nature Methods three times, namely single-cell sequencing for 2013, single-cell multimodal omics for 2019 and spatial transcriptomics for 2020. By enabling profiling at the individual-cell level, single-cell sequencing enables researchers to characterize novel cell types and interrogate intra-population heterogeneity. Given the rich information single cell data reveal, there are many challenges related to single cell analysis that remain to be addressed, including but not limited to, clustering, batch effect correction, multi-modal data integration, trajectory inference, RNA velocity, etc. Our laboratory has made some contributions to the topic of clustering, where I proposed the first computational model (i.e., SHARP) that is capable of processing 10-million cells for single-cell data analysis fast and accurately. The remaining challenges are a major focus in our lab.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/sharp_new.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Multi-Omics Analysis
The integration of multi-omics including genomics, transcriptomics, epigenetics, proteomics, metabolomics and interactomics in both bulk and single cell data, can contribute to pinpointing biomarkers of disease and physiology, and to deciphering mechanisms of associations among genotypes, phenotypes and envirotypes. Commonly, conventional models first analyze each type of omics data independently and then leverage potential (yet perhaps weak) connections among them. These models heavily rely manual interventions and different persons might yield different interpretations. To overcome these problems, our laboratory will develop computational models to automatically learn heterogeneous multi-omics data. For example, some potential machine learning algorithms include multi-kernel learning, co-learning, multimodal representation, and joint representation. The first two categories of models simultaneously learn the informative features from the multi- omics data, whereas the latter two categories automate the representations of multi-omics data in the same feature space. For single-cell multi-omics data, we can also combine our existing machine learning models to deal with high-dimensionality and big-data problems.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/mo_0929.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Spatial Transcriptomics
Spatial transcriptomics (ST) measures gene expression while preserving where each cell, and even each transcript, sits within the tissue, and was named Nature Methods' Method of the Year 2020. Elucidating single-cell heterogeneity while retaining this spatial information is crucial for understanding key aspects of cell development and differentiation, cell–cell interaction, tissue organization, tumorigenesis, and cancer progression. Spatial transcriptomics has also been used to determine the subcellular localization of mRNA molecules, which is closely related to my previous research on protein subcellular localization. More importantly, with the coupling of spatial transcriptomics and single-cell sequencing, we anticipate multimodal spatial profiling of the transcriptome, genome, and proteome simultaneously. As these technologies scale to millions of cells across tissues, donors, and platforms, the bottleneck is shifting from data generation to computation. Because spatial transcriptomics generates both sequencing and imaging data, we believe computational models will play a central role in integrating datasets, removing technical batch effects, and extracting biological insight. Our laboratory leverages machine learning and bioinformatics methods to tackle these problems.
Recently, we developed PRIME (Projection-based Robust Integration via Manifold Embedding), a scalable framework for atlas-level integration of single-cell and spatial transcriptomics data. PRIME identifies reliable cross-batch anchors through consensus voting across multiple random projections. For spatial data, it couples these expression-based anchors with a spatial-neighborhood graph built from tissue coordinates in a unified graph-Laplacian objective with a closed-form solution. This lets PRIME align batches while keeping neighboring cells spatially coherent. Across diverse benchmarks, PRIME outperforms state-of-the-art methods in both batch correction and biological conservation. It maintains cortical laminar architecture in human dorsolateral prefrontal cortex sections, preserves developmental trajectories in an eight-donor hematopoiesis atlas, and recovers known drug–target relationships in a perturbation atlas of more than one million cells.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/Spatial-transcriptomics.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Reducing Cancer Health Disparities through AI-Driven Multi-Omics Integration and Transfer Learning
Reducing cancer health disparities requires reliable clinical prediction models that benefit populations underrepresented in molecular and clinical datasets. To address this challenge, we developed MOTLAB, integrating optimized multi-omics weighting, transfer learning, and target-domain data augmentation to improve breast cancer outcome prediction. Building upon MOTLAB, we developed DAG-HEART, which incorporates biologically constrained directed acyclic graph learning and nonlinear kernel integration to uncover biologically relevant molecular signatures while enhancing predictive performance. Ultimately, these frameworks advance AI-driven precision oncology toward reducing cancer health disparities.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/DAGHEART.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Leukemia Subtyping
Leukemia is a group of hematologic malignancies arising from abnormal hematopoietic cells in the bone marrow. It is broadly classified as acute or chronic according to disease progression, and as lymphoid or myeloid according to cell lineage. Acute leukemias progress rapidly and include B-cell acute lymphoblastic leukemia (B-ALL), the most common pediatric malignancy; acute myeloid leukemia (AML); and T-cell acute lymphoblastic leukemia (T-ALL). Each exhibits molecular heterogeneity driven by diverse genetic alterations and epigenetic modifications. Accurate subtype classification is essential for understanding disease mechanisms, refining risk stratification, and guiding tailored therapy. However, conventional subtyping workflows rely primarily on morphology, immunophenotyping, cytogenetics, and targeted molecular assays, which are costly, labor-intensive, and time-consuming.
To address these limitations, we first developed RanBALL, an ensemble random projection-based model that identifies B-ALL subtypes using transcriptomic profiles alone. Extending our work to myeloid malignancies, we then developed AttentionAML, an attention-based deep learning framework that accurately classifies AML subtypes based on transcriptomic data only. Moving beyond single-modality profiling, we present OTTER (Optimal Transport-based Transcriptomics and gEnomics Representation fusion), a novel multimodal deep learning framework that jointly models RNA-seq gene expression and genomic variant data via Gromov–Wasserstein optimal transport for molecular characterization of T-ALL. We anticipate that these computational frameworks will facilitate clinical diagnosis, risk stratification, and personalized treatment in both research and clinical settings.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/Leukemia.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Medulloblastoma Subtyping
We develop machine learning methods that combine complementary molecular data to better understand tumor heterogeneity, improve cancer subtyping across cohorts, and identify candidate biomarkers for future studies of disease risk and treatment response. Medulloblastoma, a pediatric brain tumor with distinct molecular subtypes, is a focus of this work. Our RaMBat framework uses the relative ranking of gene expression within each sample, rather than absolute expression levels, to classify medulloblastoma subtypes across transcriptomic datasets affected by batch effects. Our BiMBat framework integrates paired RNA expression and DNA methylation profiles to distinguish 12 molecular subtypes and uses knowledge distillation to transfer what the paired-data model learns to separate RNA-only and methylation-only classifiers. This allows subtype prediction in cohorts where only one molecular assay is available.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/Medulloblastoma.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### EHR-Based Cardiovascular Disease Research
Cardiovascular disease is the leading cause of death worldwide, and its onset and progression are affected by multiple factors, including genetics, comorbidities, and living environment. Traditional risk scores typically rely on a small set of predefined variables and relatively simple statistical methods, limiting their ability to capture differences between patients and changes in their conditions over time. Meanwhile, electronic health records (EHRs) have accumulated vast amounts of real-world clinical data, including diagnoses, laboratory tests, medications, vital signs, and clinical notes, offering opportunities to better understand cardiovascular disease. Artificial intelligence (AI) is good at finding patterns in large and complex data that change over time. It may also find warning signs that traditional methods miss. Our research combines AI with clinical data to advance risk prediction, early detection, and personalized decision-making in cardiovascular disease. In previous work, we used EHR data to predict mortality risk in patients with acute myocardial infarction (AMI). Next, we aim to integrate multimodal data, including structured EHRs, clinical text, and electrocardiograms, to improve cardiovascular risk prediction and identify high-risk patients earlier.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/MetaAMI.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Antimicrobial Peptide (AMP) Identification
As antimicrobial resistance narrows treatment options for infectious diseases, antimicrobial peptides (AMPs) offer a promising starting point for developing new therapies. Our laboratory develops machine learning methods to screen large collections of peptide sequences and prioritize candidates for experimental testing. We first developed SAMP, which combines a random projection ensemble with proportionalized split amino acid composition to capture differences in amino acid composition across the N-terminal, middle, and C-terminal regions of a peptide. Building on this work, SAMP V2 introduces biochemical-information augmented split amino acid composition (BIA-SAAC) to capture how biochemical properties vary with residue order within each region. It integrates these features through a stacking ensemble that combines predictions from different classifiers.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/SAMP.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Machine Learning for Cancer Research, Intelligent Healthcare, and Precision Medicine
With the explosion of heterogeneous and big data in biology and medicine, machine learning has become an essential tool for cancer research, disease diagnostics, therapeutic development, and drug discovery. In addition to the omics data, our laboratory is also interested in tackling other basic, translational and clinical data in various data formats (e.g., sequencing, electronic health records, images, etc) by artificial intelligence, machine learning and data science methods to facilitate intelligent healthcare and precision medicine. By establishing extensive collaborations with clinicians, doctors, radiologists and pathologists, we develop and/or leverage computational models to help unravel the mechanisms of pathogenesis, tumorigenesis, disease diagnosis and prognosis, treatment design and drug discovery.
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/cancer_0929.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}


### Bioinformatics Tool Development
Bioinformatics tool development is one of the thematic research directions in Wan Lab. Being equipped with both machine learning and bioinformatics, Wan Lab is dedicated to develop bioinformatics tools in various domains ranging from **basic science**, **translational research**, to **clinical applications**, including but not limited to single cell analysis, antimicrobial peptide identification, cancer subtype prediction, cancer diagnosis and prognosis, protein subcellular localization, membrane protein function prediction, etc. 
![]({{ site.url }}{{ site.baseurl }}/images/slider7001400/sms_0929.png){: style="display: block; width: 80%; max-width: 900px; height: auto; margin: 15px auto;"}




### Ongoing Research Projects
Projects in Wan Lab focus on develop artificial intelligence/machine learning and bioinformatics/computational biology based methods for single cell analysis, multi-omics analysis, spatial transcriptomics, cancer research, intelligent healthcare, and precision medicine.
1. Single Cell Analysis
   * Ultra-large-scale clustering for single cell transcriptomics data analysis
   * Single Cell Multi-Omics Integration
   * Batch effect correction
   * Rare cell type detection for large-scale single cell data
2. Leukemia Subtype Identification (ALL, AML, etc)
3. Cancer Disparities by AI/ML Methods
4. Antimicrobial Peptide (AMP) Identification
5. Neuroimaging Biomarker Identification for Alcohol Use Disorder (AUD)
6. Integrating Multi-Omics and Imaging Data for Neurological Disorders (Alzheimer's Disease, Parkinson Disease, etc)
7. Prostate Cancer Research
8. Lung Cancer Characterization
9. Proteomics Data Analysis

### ... and more.
