# ReCue-CD

**When Scales Disagree: Reusing Temporal Evidence for Adaptive Refinement in Remote Sensing Change Detection**

## Overview

ReCue-CD detects changes between two remote sensing images of the same area acquired at different times. A fine-scale prediction may highlight a region that the coarse prediction overlooks. This can happen when a small change is visible only at high resolution or when an unchanged surface looks different across the two images.

ReCue-CD uses disagreement between scales to locate possible errors. It then reuses evidence from the two acquisition dates to decide how strongly to recover missed changes and suppress false alarms.

## Method

- **Difference-Preserving Temporal Alignment (DPTA)** aligns features in unchanged regions while preserving differences in changed regions. The model uses both shared features and temporal differences to form a coarse change map.
- **Scene-Adaptive Change Refinement (SACR)** compares the coarse map with a fine-scale prediction. For each image pair, it combines the preserved temporal differences, disagreement between scales, and feature reliability to guide refinement.

## Evaluation

We evaluate ReCue-CD on five benchmark datasets (LEVIR-CD, WHU-CD, GZ-CD, CDD, and SYSU-CD) using precision, recall, F1 score, and foreground IoU.

## Availability

This repository currently contains only the project overview. Source code and model weights are not publicly available.
