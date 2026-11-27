# Paper A reproduction materials

Version 1.0.0 accompanies the R7 analysis of cross-speed rotating-machinery fault diagnosis with altered adaptation-pool composition. The bundle contains scripts, data-role indices, vibration-derived feature matrices and result tables. The replay covers the healthy-reference and health-occupancy experiments, the three-draw EM sensitivity analysis, and the normalized 1× order and false-alarm diagnostic. Archived UPATRAS manifests are included so that pool membership and scoring identities can be inspected.

## Run the replay

Set up a Python 3.13 environment with the packages in requirements.txt. PyTorch was run on CPU. Run from the extracted archive root.

~~~sh
python -m pip install -r requirements.txt
python review_followup_20261120/a_r7_anchor.py
python review_followup_20261120/a_r7_order_diagnostics.py
python review_followup_20261120/a_r6_em_draws.py high_to_low
python review_followup_20261120/a_r6_em_draws.py low_to_high
~~~

The first command fits the same source model for both UPATRAS healthy-pool tables and verifies their overlap in all 84 matched scoring groups. The four-channel and Paderborn scripts preserve acquisition-level and bearing-level role separation. The EM draws replay the original held-out predictions before summarizing the parameter contrasts. The archived result tables are available in the corresponding evidence directories. The order diagnostic uses the included per-record synchronous amplitude summaries. A CJK font is needed for the Chinese version of the plot.

## Original data

The included feature matrices are derived from the datasets below. Raw waveforms are distributed by their original publishers. This archive does not grant rights beyond the applicable original dataset terms.

- UPATRAS Rotating Machinery Vibration Dataset, Bourdalos and Sakellariou, CC BY 4.0. https://doi.org/10.17632/42v3s74gf9.1
- Four-Channel Vibration Dataset for Cross-Speed Rotating-Machinery Fault Diagnosis, Qasim and Almubarak, CC BY 4.0. https://doi.org/10.17632/y8mv28hjwb.1
- Paderborn Bearing Data Center, CC BY-NC 4.0. https://mb.uni-paderborn.de/en/kat/research/bearing-datacenter/data-sets-and-download

The SHA-256 manifest identifies the exact archived inputs and results.
