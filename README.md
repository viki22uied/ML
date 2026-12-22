# Content Refresh Scoring

Which web pages should an editor fix first? This project ranks 30,000 pages by the risk that they lose search traffic. It gives a reason for each page.

It is my work from the FlyRank ML internship. The data is anonymized.

## Results

All tests use clients the model has never seen.

| Test | Model (AUC) | Simple rule (AUC) |
|---|---:|---:|
| Full March data | 0.846 | 0.684 |
| Starter data | 0.750 | 0.627 |
| Starter data, different client split | 0.606 | not run |

- **The score depends on the split.** With only 32 clients, the starter result moved from 0.750 to 0.606. No single number should be trusted alone.
- **A random split looked much better than it was.** It gave 0.92 precision on the top 50 pages. Splitting by client gave 0.56.

Read the [full report](work/capstone_report.md).

## Run It

```bash
pip install -r requirements.txt
python scripts/run_all.py
```

This runs the starter data test. A re-run in December 2026 gave 0.747 for the model and 0.627 for the simple rule. Library versions can move it a little. The full March data needs access from FlyRank.

## Where Things Are

| Folder | What is in it |
|---|---|
| `work/` | My notebooks, results and report |
| `scripts/` | The starter pipeline from FlyRank |
| `notebooks/` | The starter lessons from FlyRank |
| `docs/internship-guide.md` | The original internship guide |

## License

The code uses the MIT license. See [LICENSE](LICENSE). The data uses the terms in [DATA_USE.md](DATA_USE.md).
