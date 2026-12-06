# Template-Guided Prototype Retrieval for Modality-Missing RGBT Tracking (TPR-Track)

The official source code for **Template-Guided Prototype Retrieval for Modality-Missing RGBT Tracking**, which is accepted by **AAAI 2027**.

> **Note:** The code and pre-trained models are currently being organized and will be released soon.

---

## Motivation & Paradigm Comparison

When either RGB or TIR modality is missing, prevailing approaches either reconstruct the absent observation holistically or compensate for entangled representations implicitly. **TPR-Track** reformulates modality-missing RGBT tracking into selective recovery of missing modality-specific features while reusing shared target semantics from the observed stream.

<p align="center">
  <img src="Method.png" width="90%" alt="Paradigm Comparison and Feature Recovery Visualization">
</p>

---

## Framework

**TPR-Track** consists of two core modules built upon a weight-shared ViT backbone:
* **Mutual Information Feature Decoupling (MIFD):** Separates each modality representation into cross-modal shared semantics and modality-specific components via InfoNCE alignment and HSIC independence constraints.
* **Template-Guided Prototype Retrieval (TPR):** Comprises **Template-Guided Prototype Memory (TPM)** to suppress background interference and build compact modality-specific codebooks, and **Template-Guided Feature Recovery (TFR)** to retrieve target-relevant prototypes for recovering the absent modality-specific component.

<p align="center">
  <img src="Framework.png" width="95%" alt="Overview of TPR-Track">
</p>

---

## Datasets

We evaluate TPR-Track on both complete-modality and modality-missing RGBT tracking benchmarks:
* **Complete-Modality:** LasHeR, RGBT210, RGBT234
* **Modality-Missing:** LasHeR-Miss, RGBT234-Miss

---

## Train

We utilize **1 Nvidia RTX 4090 GPU** for training on the LasHeR dataset. Run the training script with:

```bash
bash train.sh
```

---

## Test

We utilize **1 Nvidia RTX 4090 GPU** for testing. Evaluate the trained model with:

```bash
python test.py
```

---

## Experimental Results

Quantitative comparison with state-of-the-art trackers on complete-modality (LasHeR, RGBT210, RGBT234) and modality-missing (LasHeR-Miss, RGBT234-Miss) benchmarks:

<p align="center">
  <img src="Comparison.png" width="95%" alt="Comparison with State-of-the-Art Trackers">
</p>

---

## Acknowledgement

Our implementation is built upon [OSTrack](https://github.com/botaoye/OSTrack). We thank the authors for their great open-source codebase.
