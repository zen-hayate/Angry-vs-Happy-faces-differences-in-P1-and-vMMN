# Angry vs. happy faces: P1 and visual mismatch negativity (vMMN) in a roving oddball task
 
This is a hypothesis-driven, group-level ERP analysis of public EEG data (**N = 91**) in Python
 
While practicing EEG preprocessing and ERP on a single subjects data, I noticed two things the vMMN looked smaller for angry than for happy faces, and the P1 looked larger for angry faces. So I tried to tests whether either pattern holds across participants, or whether it was noise or a preprocessing slip on my part.
 
**TLDR results:** the P1 effect replicated strongly (angry > happy, t = 8.12, p < .001 *d*z = 0.85). The vMMN effect did not: it was in the opposite direction and not statistically significant (t = −1.72, *p* = .089).
 
---
 
## Hypotheses
 
- **H1 (vMMN):** vMMN = ERP(rep 1) − ERP(rep 5) is *less negative* for angry than for happy faces, i.e. vMMN(angry) − vMMN(happy) > 0.
- **H2 (P1):** P1 is *larger* for angry than for happy faces.
 
## Method
 
- **Dataset:** *Loneliness EEG – Roving Oddball Task*, OpenNeuro [ds007827](https://openneuro.org/datasets/ds007827). I used the authors' **preprocessed**(`derivatives/sub-*/eeg/*_task-RovingOddball_eeg-epo.fif.gz`).
- **Task:** roving oddball with angry and happy faces; 1,500 trials per participant in 4 blocks of 375 (per the dataset documentation). Epochs are labelled `emotion/repetition`: `angry/1`, `angry/5`, `happy/1`, `happy/5`.
- **Participants:** the 7 participants flagged for exclusion in `participants.tsv` were removed, plus `sub-01`, the participant I used while practising, so that the hypothesis test is not circular. So **N = 91** remained. The dataset's loneliness variable is not used and all included participants are pooled.
- **Context:** the dataset accompanies a study of loneliness and face processing by Bathelt, Dijk & Otten (see Credits below).
 
**Pipeline**
 
1. Load each participant's epochs with MNE-Python, reorder channels to the BioSemi 64 layout, set the montage, and interpolate channels marked bad.
2. Average epochs per condition to get one ERP per participant × condition (4 conditions × 64 channels × 91 participants).
3. Plot ROI grand averages with 95% CIs.
4. Compute each participant's vMMN difference wave (rep 1 − rep 5) per emotion.
5. Extract **mean amplitudes** over the ROI and windows below, then run *t*-tests and Bayes factors.
 
**Pre-specified analysis choices**
 
| Choice | Setting |
| --- | --- |
| ROI | PO7, PO8, O1, O2, Oz, P7, P8 (averaged) |
| P1 window | 80–130 ms (emotion effect averaged over repetitions 1 and 5) |
| vMMN window | 150–300 ms |
| Measure | Mean amplitude (µV) |
| Inference | One-sample *t* on difference scores (= paired *t*), dz, default Bayes factor |
 
## Results
 
Figures:
 
![Grand-average ERPs in the occipito-parietal ROI](figures/erp_roi_grand_average.png)
 
![vMMN difference waves](figures/vmmn_difference_waves.png)
 
| Test | Mean (µV) | *t*(90) | *p* | dz | BF₁₀ | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| vMMN (rep 1 − rep 5), angry, vs 0 | −0.88 | −7.79 | < .001 | 0.82 | 7.8 × 10⁸ | vMMN present |
| vMMN, happy, vs 0 | −0.67 | −6.77 | < .001 | 0.71 | 8.0 × 10⁶ | vMMN present |
| **H1:** vMMN, angry − happy (predicted > 0) | ≈ −0.21 | −1.72 | .089 | 0.18 (wrong sign) | 0.48 | **Not supported** |
| **H2:** P1, angry − happy (predicted > 0) | ≈ +0.60 | 8.12 | < .001 | 0.85 | 3.5 × 10⁹ | **Supported** |
 
Tests are one-sample *t*-tests on per-participant difference scores (equivalent to paired *t*-tests), two-sided, with default Bayes factors from pingouin. dz (Cohen's d for paired data) is shown unsigned, as pingouin reports it.
 
## Discussion
 
The vMMN appears for both emotions in the expected region and latency, which is good sanity check for the pipeline.
 
The Angry faces evoke a larger P1 than happy faces, and the effect looks the same for repetition 1 and repetition 5 (2.29 vs 2.29 µV for angry, 1.68 vs 1.69 µV for happy), so it is not a novelty or repetition effect.
 
There is no support found for a smaller vMMN to angry faces.
 
My single-participant impression was right for P1 and wrong for vMMN, which was the reason to test at group level.
 
A full write-up is in **REPORT.md**.
 
---
 
## Reproduce
 
Download the dataset thr default folder is named `ds007827`
 
```python
import openneuro
openneuro.download(dataset='ds007827', target_dir='ds007827', include=['participants.tsv', 'derivatives'])
```
 
Then open and run `Differences_between_angry_vs_happy_faces_for_P1___vMMN_in_roving_oddball_-_Analysis.ipynb`.
 
## Data source
 
Joe Bathelt, Corine van Dijk, and Marte Otten (2026). Loneliness EEG - Roving Oddball Task. OpenNeuro. [Dataset] doi: doi:10.18112/openneuro.ds007827.v1.0.1
 
Bathelt, J., Dijk, C., & Otten, M. *Loneliness in the Brain: Distinguishing Between Hypersensitivity and Hyperalertness.* OSF Preprints. https://doi.org/10.31219/osf.io/j5v9b_v4
