# Model Evaluation: A Metric That Chose Itself

## Objective
I checked whether a "winning" model really wins, by putting intervals on every evaluation number and comparing models with paired intervals.

## Methodology
- Fit three models (logistic regression, random forest, gradient boosting) on simulated data and scored them four ways on one test set of 3,000 rows: accuracy at 0.5, ROC AUC, average precision, and minimum expected cost with a missed case costing 10 times a false alarm.
- Put a bootstrap interval on every score by resampling the test rows 1,000 times.
- Used decision curve analysis, where the threshold 1/11 stands for the 10 : 1 cost ratio, to compare net benefit with treating everyone.
- Wrote my own paired bootstrap function that scores both models on the same resampled rows, to get an interval on the gap between them.
- Shipped a module (`src/evaluation.py`) in which every comparison of two models comes with a paired interval.

## Key Findings
- Three different models came out best: boosting on accuracy (0.8920) and average precision (0.7188), the forest on ROC AUC (0.8980), and logistic regression on expected cost (0.4347). The metric decides the winner.
- The forest's ROC AUC interval was 0.8837 to 0.9120, which is much wider than the differences between the models.
- At the 1/11 threshold, logistic regression had a net benefit of 0.1339, compared with 0.0954 for treating everyone.
- With my paired bootstrap, the forest's ROC AUC lead over boosting was 0.0077, with an interval of 0.0019 to 0.0136. Comparing models on the same rows gives a much tighter interval than two separate ones.
