<div align="center">

# Diet and Disease

Hypothesis testing and bootstrapping on cardiovascular-disease studies

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Course](https://img.shields.io/badge/UC%20Berkeley-Data%208-003262)

<img src="docs/images/causes_of_death_1900_2015.png" alt="US age-adjusted death rates by cause, 1900-2015" width="480">

</div>

## Overview

A statistical investigation of cardiovascular disease, one of the leading causes of death in the world. It was built as Project 2 for UC Berkeley's Data 8 (Foundations of Data Science), Fall 2021. The notebook uses four datasets: a century of US death rates, the Framingham Heart Study, the Nurses' Health Study, and a simulated diet study. With them it practices simulation-based inference: hypothesis tests, permutation (A/B) tests, bootstrap confidence intervals, and the multiple-testing problem.

## Highlights

- Reshaped long-format death-rate data with `pivot` to compare chronic and infectious causes of death from 1900 to 2015
- Tested whether the Framingham sample is representative of the US population, using a simulated test on diabetes prevalence
- Ran a permutation test of the link between cholesterol and coronary heart disease
- Bootstrapped the relative risk of heart attack for hormone replacement therapy (HRT) users
- Ran 50 independent hypothesis tests to show how often false positives appear at a 0.05 cutoff

## Results

| Framingham permutation test (cholesterol vs. CHD) | Bootstrap relative risk for HRT, with 95% CI |
| --- | --- |
| ![Permutation test](docs/images/framingham_cholesterol_permutation_test.png) | ![Bootstrap CI](docs/images/hrt_relative_risk_bootstrap_ci.png) |

Key numbers from the notebook outputs:

- **Diabetes prevalence:** the Framingham sample's prevalence differs from the national rate (0.93%) by 0.018. This is far in the tail of 5,000 simulated values, so the sample is not representative on this measure.
- **Cholesterol and heart disease:** people who developed CHD had a mean total serum cholesterol (`TOTCHOL`) **16.6 higher** than those who did not. None of the 500 permutations reached that difference (**p ≈ 0**).
- **HRT (Nurses' Health Study):** the sample relative risk of heart attack was **0.47**. The 95% bootstrap CI is **[0.296, 0.730]**, which excludes 1. HRT was associated with *lower* risk, but the study is observational, so this could be confounding (healthier women choosing HRT).
- **Multiple testing:** 50 samples of 100 people were each tested at a 0.05 cutoff. None rejected the null (0% observed vs. 5% expected false positives).

## Approach

1. **Causes of death:** `group` / `pivot` on age-adjusted death rates, plus line plots showing the epidemiological transition.
2. **Framingham Heart Study:** a one-sample simulation with `sample_proportions`, then an A/B permutation test by shuffling the `ANYCHD` labels.
3. **Nurses' Health Study:** a `relative_risk` function, `one_bootstrap_rr` resampling, and a percentile CI from 2,001 saved bootstrap estimates.
4. **Diet study:** a `complete_test` function that returns a p-value from 100 simulations, repeated over 50 random samples.

Written answers also cover causation vs. association, selection bias, and the ethics of the National Heart-Diet Study's trial at Faribault State Hospital.

## Project Structure

```
.
├── notebooks/
│   └── cardiovascular_disease_analysis.ipynb   # full analysis with outputs
├── docs/images/                                # plots extracted from the notebook
├── archive/                                    # original placeholder README
└── README.md
```

## Getting Started

The notebook reads course-provided data files that are **not included** here: `causes_of_death.csv`, `framingham.csv`, `NHS.csv`, `bootstrap_rrs.csv`, and `population.csv`. It also imports the course helper module `d8err`. Place the files in `notebooks/` next to the notebook. The saved outputs let you read the analysis without them.

```bash
pip install datascience numpy matplotlib jupyter
jupyter notebook notebooks/cardiovascular_disease_analysis.ipynb
```

The autograder cells (`otter`, `grader.check(...)`) need the course's test files and can be skipped.

## Tech Stack

Python, Jupyter, `datascience`, NumPy, Matplotlib

## Acknowledgments

Built for **UC Berkeley Data 8: Foundations of Data Science** (Fall 2021). The project skeleton, questions, datasets, and autograder tests were provided by the course staff. I wrote the solution code and the written answers.
