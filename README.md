# PHA-Spectral-Analysis
Automated spectral analysis pipeline for Potentially Hazardous Asteroids (PHAs) using reflectance data from SMASS and other catalogs. Includes preprocessing, spectral slope and band depth calculations, classification (C/B/Q/X/S-type), and visualization of individual and combined spectra.
# 🌌 PHA-Spectral-Analysis

### Automated Spectral Analysis of Potentially Hazardous Asteroids (PHAs)

This repository provides a fully automated Python pipeline for analyzing reflectance spectra of Potentially Hazardous Asteroids (PHAs).  
It processes `.txt` spectral data files, computes slope and band depth, classifies spectral type, and generates both individual and combined plots.

---

## 🚀 Features
- Reads asteroid reflectance spectra (wavelength–reflectance–error) provided by SMASS Catalog Database[http://smass.mit.edu/catalog.php?sort=num&mpcc=on&text=off]
- Automatically filters data using confidence level (≥3)
- Normalizes spectra at 0.55 µm
- Calculates:
  - **Spectral Slope (% / 0.1 µm)**
  - **Band Depth (%)**
- Classifies asteroids into:
  - C-type, B-type, Q-type, X-type, S-type, or D-type
- Generates:
  - Individual spectral plots
  - Combined comparative plot
  - CSV classification summary

---

## 📂 Example Directory Structure
