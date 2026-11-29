# Status

_Overwrite this file after every meaningful step._

- **Last updated:** 2026-11-29 01:00 UTC
- **Discord:** The webhook is stored at `~/.config/latex-slm/discord_webhook` (mode 600), not in git. A finished eval is an embed with the chart. While a train is running, the post is `--status` only: one model is under training, plus the provider and the meter. After the train finishes and before a new eval, the post uses `--headline` and still has no score chart. Older score posts are not repeated.
- **Automation:** The 10-minute loop checks the existing Colab session first. If that session has no free GPU, it uses `aside-cua` on the existing Helium window and runs the Kaggle notebook `https://www.kaggle.com/code/techparamveer/latex-slm/edit`. On the Colab usage-limit dialog, leave Close, Connect without GPU, and Pay As You Go unclicked. Every reply that reports scores shows the base-vs-tuned chart (`html_preview`, then `html_render`), including when another agent gathered the numbers. Discord gets the score embed only after a new eval. While training is running it gets a status embed and does not repeat older scores. The same rules are in `AGENTS.md`.
- **Phase:** EXP-011 eval is in `results/EXP-011/`. The bracket model beats the base on compile and similarity. Gen and fim exact stay 0. There is no real-test JSON.
- **Branch / commit:** `grok/train`. The notebook is unpacked at `cb59fe3`. This status update is the next commit.
- **Running now:** Nothing is training. The Kaggle editor is `Running Draft Session (3m)` on the saved `GPU T4 x2` session. Output disk `9.6 / 19.5 GiB`. A reader cell printed `FULL011` from `outputs/EXP-011/eval`. `colab_status` was `connected: false`. `open_colab_browser_connection` was not called. Pay As You Go was not clicked.
- **Latest numbers:** EXP-011, notebook commit `cb59fe3`, synthetic test on `data/arxiv-1500/sft`. Base vs tuned: fix n=27 compile 0.185 vs 0.556, exact 0.111 vs 0.407, similarity 0.876 vs 0.956; gen n=25 compile 0.000 vs 0.760, exact 0.000 vs 0.000, similarity 0.087 vs 0.207; fim n=106 exact 0.000 vs 0.000, similarity 0.082 vs 0.157; conv n=38 compile 0.421 vs 0.868, exact 0.026 vs 0.500, similarity 0.634 vs 0.889. Files are `results/EXP-011/`. No real-test JSON.
- **Next step:** Leave the arxiv-1500 snippets in place. Do not start another train on that same data until a new leakage check passes. Gen and fim exact are still 0, and fix and conv are below the EXP-010 tuned scores. A real-test set is still missing.
- **Blockers:** Colab still has no free GPU. No real-test JSON. Gen and fim exact match are 0 for both base and tuned on EXP-011.
- **Questions for the user:** None.
