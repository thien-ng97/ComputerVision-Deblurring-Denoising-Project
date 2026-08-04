# EECS 4422 — Frequency-Domain Deblurring & Denoising

Restoring images degraded by blur (camera shake / defocus) or sensor noise, by implementing Fourier-domain restoration methods and comparing them against spatial-domain baselines.

**Course:** EECS 4422 Computer Vision  
**Dataset:** [CBSD68](https://github.com/majedelhelou/denoising_datasets) (68 clean colour images, ~321×481)  
**Metrics:** PSNR, SSIM, runtime (ms/image)

| Half | Owner | Status |
|------|--------|--------|
| Deblurring | Simon Posluns | Complete — code, results, LaTeX report |
| Denoising | Thien Nguyen | Complete — code, results, LaTeX report |

---

## What this project does

1. Start from **clean** CBSD68 ground-truth images.
2. **Synthetically degrade** them (known Gaussian blur *or* additive white Gaussian noise).
3. **Restore** with classical Fourier methods (and spatial baselines for denoising).
4. **Score** each restoration against the clean original (PSNR / SSIM / time).
5. Write side-by-side panels and auto-generate figures/tables for the LaTeX reports.

Using synthetic degradation (instead of GoPro) means the blur/noise model is known exactly and a clean ground truth always exists for evaluation.

---

## Repo layout

```
├── CBSD68/                          # clean reference images (68 PNGs)
├── requirements.txt
├── project-explained-simply.pdf     # plain-English study guide (optional)
│
├── deblurring/
│   ├── degrade-deblur.py            # blur + restore + metrics + report hooks
│   ├── blurred/sigma_2/             # synthetically blurred inputs
│   ├── deblurred-imgs/              # one subfolder per method
│   ├── Combined/                    # side-by-side comparison strips
│   └── frequency-domain-deblurring-report/
│       ├── frequency-domain-deblurring.tex / .pdf
│       ├── results-table.tex
│       └── results.pdf
│
└── denoising/
    ├── degrade-denoise.py           # noise + restore + metrics + report hooks
    ├── noisy/sigma_25/              # synthetically noisy inputs
    ├── denoised-imgs/               # one subfolder per method
    ├── Combined/                    # side-by-side comparison strips
    ├── frequency-domain-denoising.tex / .pdf
    ├── results-table.tex
    ├── results.pdf
    └── sample-panels.tex
```

---

## Setup

Python 3.10+ recommended. From the repo root:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Dependencies: `numpy`, `pillow`, `scikit-image`, `matplotlib`, `scipy`.

To rebuild the LaTeX PDFs you need a TeX engine (e.g. [MacTeX](https://tug.org/mactex/) / TeX Live, or `brew install tectonic`).

---

## Deblurring (Simon)

### Degradation

Isotropic Gaussian blur with **σ = 2**, applied as circular convolution in the Fourier domain:

```
F = H · G
```

The same transfer function `H` is used for both blurring and restoration.

### Methods

| Method | Idea |
|--------|------|
| Inverse filter | `Ĝ = F / H` (with ε-floor on \|H\|) |
| Wiener | `Ĝ = H* F / (\|H\|² + K)` |
| Wiener (oracle) | Same, but uses true signal PSD — upper bound only |
| Constrained least squares (Laplacian) | `Ĝ = H* F / (\|H\|² + γ\|P\|²)` |

### How to run

```bash
cd deblurring
python degrade-deblur.py blur                  # write blurred/sigma_2/
python degrade-deblur.py deblur                # restore all methods + metrics
python degrade-deblur.py sweep                 # epsilon sweep for inverse filter
python degrade-deblur.py test                  # sanity checks

# useful flags
python degrade-deblur.py deblur --sigma 2 --limit 5 --no-combined
```

### Headline results (68 images, σ = 2)

| Method | PSNR (dB) | Δ PSNR | SSIM | ms/image |
|--------|-----------|--------|------|----------|
| Blurry input | 24.29 | — | 0.6703 | — |
| Inverse filter | 19.50 | −4.79 | 0.3454 | 24 |
| Wiener | 27.84 | +3.56 | 0.8242 | 24 |
| Wiener (oracle) | 28.19 | +3.90 | 0.8259 | 36 |
| CLS (Laplacian) | 27.84 | +3.55 | 0.8263 | 27 |

**Takeaway:** naive inverse filtering amplifies quantization noise and *hurts*; Wiener and CLS both recover ~+3.5 dB.

Report: `deblurring/frequency-domain-deblurring-report/frequency-domain-deblurring.pdf`

---

## Denoising (Thien)

### Degradation

Additive white Gaussian noise with **σ = 25/255** (8-bit grey levels):

```
f = g + n,    n ~ N(0, σ²)
```

No blur (`H = 1`). Images are written to 8-bit PNG, so a small quantization term is also present when restoring from disk.

### Methods

**Fourier-domain**

| Method | Idea |
|--------|------|
| Ideal LPF | Keep frequencies with `D ≤ D₀`, zero the rest (`D₀ = 0.08`) |
| Butterworth LPF | Soft cutoff: `H = 1 / (1 + (D/D₀)^{2n})` |
| Gaussian LPF | `H = exp(−D² / (2 D₀²))` |
| Wiener | Per-frequency shrink from estimated `P_g` / `P_n` |
| Wiener (oracle) | Uses true `\|G\|²` — upper bound only |

**Spatial baselines** (required by the project brief)

| Method | Default params |
|--------|----------------|
| Gaussian smoothing | `σ_s = 1` px |
| Median filter | disk radius 1 |
| Bilateral filter | `σ_color = 0.08`, `σ_spatial = 2` |

### How to run

```bash
cd denoising
python degrade-denoise.py noise                 # write noisy/sigma_25/
python degrade-denoise.py denoise               # restore all methods + metrics
python degrade-denoise.py sweep                 # Butterworth cutoff sweep
python degrade-denoise.py test                  # sanity checks

# useful flags
python degrade-denoise.py denoise --sigma 25 --cutoff 0.08 --limit 5
python degrade-denoise.py denoise --source memory   # skip 8-bit round-trip
```

### Headline results (68 images, σ = 25/255)

| Method | PSNR (dB) | Δ PSNR | SSIM | ms/image |
|--------|-----------|--------|------|----------|
| Noisy input | 20.54 | — | 0.4174 | — |
| Ideal LPF | 22.71 | +2.17 | 0.5312 | 13 |
| Butterworth LPF | 23.43 | +2.90 | 0.6055 | 14 |
| Gaussian LPF | 23.87 | +3.33 | 0.6341 | 14 |
| Wiener | 24.26 | +3.72 | 0.5512 | 14 |
| Wiener (oracle) | 27.36 | +6.82 | 0.7431 | 20 |
| Gaussian (spatial) | **25.96** | **+5.43** | **0.6913** | **2** |
| Median | 24.28 | +3.75 | 0.5552 | 12 |
| Bilateral | 25.94 | +5.41 | 0.6847 | 105 |

**Takeaway:** among practical methods, spatial Gaussian / bilateral beat the Fourier LPFs on this noise level; the oracle shows remaining headroom if true signal statistics were known.

Report: `denoising/frequency-domain-denoising.pdf`

Rebuild the PDF after editing the `.tex`:

```bash
cd denoising
tectonic frequency-domain-denoising.tex
# or: pdflatex frequency-domain-denoising.tex
```

---

## Evaluation details

- **PSNR** — pixel fidelity vs ground truth (higher is better; `data_range = 1.0`).
- **SSIM** — structural similarity over local windows (higher is better).
- **Runtime** — wall-clock ms per image for the restore step only.
- Restored images are clipped to `[0, 1]` before scoring.
- Oracle Wiener methods **peek at the ground truth** and are reported as upper bounds, not fair competitors.

---

## Typical workflow

```bash
# one-time setup
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# deblurring end-to-end
cd deblurring
python degrade-deblur.py blur
python degrade-deblur.py deblur

# denoising end-to-end
cd ../denoising
python degrade-denoise.py noise
python degrade-denoise.py denoise
```

Each `deblur` / `denoise` run refreshes:

- restored PNGs under `*-imgs/`
- `Combined/` comparison strips
- `results.pdf` + `results-table.tex` (+ `sample-panels.tex` for denoising)

---

## Notes

- `.venv/`, `__pycache__/`, and `.DS_Store` are gitignored.
- Large image folders (`Combined/`, restored outputs) are committed so the reports and visual results work out of the box; they can be regenerated with the scripts above.
- For a plain-English walkthrough of concepts and results, see `project-explained-simply.pdf`.
