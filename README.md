<h1 align="center">P300 Experiment Application</h1>

<p align="center">Visual oddball P300 experiment with LSL marker streaming to LabRecorder</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Lab_Streaming_Layer-334155?style=flat-square" alt="Lab Streaming Layer">
  <img src="https://img.shields.io/badge/OpenBCI-1d4ed8?style=flat-square" alt="OpenBCI">
  <img src="https://img.shields.io/badge/EEG-7c3aed?style=flat-square" alt="EEG">
</p>

<p align="center"><a href="#setup">Setup</a> · <a href="#lsl--labrecorder-workflow">Recording workflow</a> · <a href="#marker-codes">Marker codes</a> · <a href="#output-files">Outputs</a></p>

## How it fits together

```mermaid
flowchart LR
  A[P300 app] -->|P300Markers| L[LabRecorder]
  O[OpenBCI GUI] -->|EEG stream| L
  L --> X[.xdf file<br/>time-aligned]
  A --> F[trials.csv<br/>events.json<br/>metadata.json]
```

---

## Project structure

```
p300_app/
├── main.py                # Entry point
├── config_window.py       # Setup GUI
├── experiment_window.py   # Stimulus display engine
├── trial_generator.py     # Randomization logic
├── lsl_markers.py         # LSL outlet → LabRecorder
├── session_logger.py      # trials.csv / events.json / metadata.json
├── utils.py               # Paths, timestamps, helpers
└── requirements.txt
```

---

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## LSL / LabRecorder workflow

1. Start **OpenBCI GUI** → enable LSL EEG stream
2. Start **LabRecorder** → it will detect both streams:
   - Your EEG stream (from OpenBCI)
   - `P300Markers` (from this app)
3. Press **Start** in LabRecorder
4. Run `python main.py` and complete the experiment
5. Stop LabRecorder → `.xdf` file contains EEG + markers time-aligned

---

## Marker codes

| Code | Event |
|------|-------|
| 11   | Standard stimulus onset |
| 22   | Target stimulus onset |
| 33   | Participant response |
| 99   | Session start |
| 00   | Session end |

---

## Output files

All saved to `~/P300_data/sub-<ID>_ses-<TIMESTAMP>/`

| File | Content |
|------|---------|
| `trials.csv` | One row per trial: onset, RT, accuracy |
| `events.json` | Chronological LSL event log |
| `metadata.json` | Full config snapshot + session summary |

---

## Default parameters

| Parameter | Default |
|-----------|---------|
| Total trials | 600 |
| Blocks | 6 × 100 trials |
| Target probability | 20% |
| Stimulus duration | 120 ms |
| Fixation duration | 500 ms |
| ITI | 900 to 1200 ms jittered |
| Practice trials | 30 |