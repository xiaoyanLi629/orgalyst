<div align="center">

# Orgalyst

**A conversational analysis system for organoid bright-field images**

One sentence in, a reproducible report out: every number is computed by a deterministic toolkit and explained by an assistant that follows a written protocol.

[![Competition: AI4S Pazhou, End-to-End System](https://img.shields.io/badge/competition-AI4S%20Pazhou%20%C2%B7%20End--to--End%20System-1B262C.svg)](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_demo_en.mp4)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0E7A6C.svg)](LICENSE)
[![Weights on Hugging Face](https://img.shields.io/badge/weights-Hugging%20Face-FFD21E.svg)](https://huggingface.co/XiaoyanLi/orgalyst-weights)
[![Data: OrgLine CC-BY-4.0](https://img.shields.io/badge/data-OrgLine%20CC--BY--4.0-5A6A70.svg)](https://doi.org/10.5281/zenodo.16355179)

[![Project page](https://img.shields.io/badge/Project%20page-lixiaoyan629.com-F277C8?style=for-the-badge)](https://lixiaoyan629.com/projects/orgalyst/)
[![Technical report](https://img.shields.io/badge/Technical%20report-PDF-1B262C?style=for-the-badge)](docs/technical_report_en.pdf)
[![Demo video](https://img.shields.io/badge/Demo%20video-3%3A17-1B262C?style=for-the-badge)](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_demo_en.mp4)
[![Weights](https://img.shields.io/badge/Weights-Hugging%20Face-1B262C?style=for-the-badge)](https://huggingface.co/XiaoyanLi/orgalyst-weights)

<picture>
  <source srcset="docs/assets/hero.webp" type="image/webp">
  <img src="docs/assets/hero.gif" alt="Animated sketch of one run on a real intestinal test photograph: organoid outlines appear one by one under a scan line while the count rises to 146, followed by the median diameter of the 135 organoids kept for measurement." width="760">
</picture>

<sub>One run on a real test photograph from the OrgLine dataset (CC-BY-4.0). The outlines and numbers are the toolkit's own output; the request wording is illustrative.</sub>

</div>

*AI4S Open Innovation: AI for Life Science · 5th Pazhou Algorithm Competition · AI + Organ-on-a-Chip. Category: End-to-End System. Team **Orgalyst Lab**.*

## At a glance

<table>
<tr>
<td align="center" width="33%"><b><big>0.967</big></b><br>segmentation AP50, brain organoids<br><sub>zero-shot cyto3: 0.005 · technical report, Table 1</sub></td>
<td align="center" width="33%"><b><big>ρ = 0.963</big></b><br>automatic area against expert area<br><sub>brain, 237 images · technical report, Table 3</sub></td>
<td align="center" width="33%"><b><big>12 of 12</big></b><br>natural-language tasks passed<br><sub>Claude backend · technical report, Table 4</sub></td>
</tr>
</table>

Orgalyst has two layers. The **toolkit** is a plain Python package and command-line tool that needs no language model. The **assistant** is built on the Claude Agent SDK, reaches the toolkit through six MCP tools and never computes a number itself. Everything was developed and evaluated on the public OrgLine dataset; no private data and no additional annotation were used.

## Contents

- [Why](#why)
- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Demo videos](#demo-videos)
- [Quick start](#quick-start)
- [Results](#results)
- [Repository layout](#repository-layout)
- [Documents](#documents)
- [Limitations](#limitations)
- [Team](#team)
- [Licence and citation](#licence-and-citation)

## Why

Organoid and organ-on-a-chip experiments produce bright-field micrographs every day, and the questions are always the same: *how many, how big, has anything changed*. The algorithms exist (Cellpose, OrganoID and OrgaSegment segment organoids well), but a bench scientist still has to install an environment, pick a model and tune a diameter parameter, then reinvent the measuring, statistics and reporting. Three months later nobody can say which model produced a given number.

Orgalyst closes that gap with two layers:

| Layer | What it is | What it guarantees |
|---|---|---|
| **`orgalyst` toolkit** | A Python package and CLI: organ-specific Cellpose segmentation, YOLO counting with calibrated thresholds, morphometry, two-level quality control, group statistics, growth curves, a single-file HTML report and a provenance manifest. | Needs **no language model**. Every run records input hashes, weight hashes, parameters and versions, so every number can be recomputed. |
| **Conversational assistant** | A Claude Agent SDK assistant that reaches the toolkit through six MCP tools and follows a written analysis protocol (a *skill*). Terminal and multi-user web editions. | Understands the request, picks the organ weights, checks the results and reports in a fixed format. It **never computes a number itself**. |

## What it does

<table>
<tr><td width="50%"><img src="docs/assets/overview_board.png" alt="Storyboard of the complete journey of one intestinal organoid image through the system, with Chinese labels: the user's sentence, tool selection, size estimation, rescaling, tiling, a U-Net with intestine-specific weights, three network outputs, tracking into 146 outlines, measurement, quality control, statistics, and the report with its run record."></td>
<td>

**The journey of one image.** From the user's sentence to tool selection, size estimation, rescaling, tiling, a U-Net loaded with intestine-specific weights, flow and probability maps, tracking into 146 outlines, then measurement, quality control, statistics, and finally the report with its run record. Labels in the figure are Chinese; the interactive version is [`docs/orgalyst_scene.html`](docs/orgalyst_scene.html).

**Ask in plain language:**
- *"How many organoids are in these images?"* → detector count per image
- *"Analyse these intestinal organoids, size and shape"* → segmentation, morphometry, report
- *"Pixel size is 3.16 µm"* → results in micrometres (never estimated when unknown)
- *"Which segmentations are unreliable?"* → flip and rotate agreement flags
- *"Is there a difference between control and treated?"* → Mann-Whitney, Cliff's delta, box plot
- *"How much did it grow from day 2 to day 30?"* → growth curves per individual
- *"Which model and parameters? How do I reproduce this?"* → the manifest

</td></tr>
</table>

<details>
<summary><b>Toolkit capabilities in detail</b></summary>

- **Segmentation.** Cellpose 3 with **organ-specific weights** (cyto3 fine-tuned separately on brain, intestine, pancreatic cancer and colon) and a **per-organ diameter strategy** (`model`, `sizemodel` or two-pass `refine`), which fixes the scale failure that makes the generalist Cellpose miss 400-pixel brain organoids entirely. Unknown organs fall back to the generalist model with an explicit low-accuracy notice.
- **Counting.** One YOLO11m detector trained jointly on three organs; confidence thresholds calibrated per organ on the validation set (0.50 / 0.45 / 0.40) instead of the mAP-oriented default 0.25.
- **Morphometry.** Area, equivalent diameter, perimeter, circularity, solidity, aspect ratio and a border flag; micrometre columns when a pixel size is given; border-touching instances are excluded from summaries by default and counted.
- **Quality control.** Image-level sharpness, illumination and saturation; instance-level test-time-augmentation agreement (four dihedral transforms) that flags unstable segmentations in orange.
- **Statistics and growth.** Mann-Whitney or Kruskal-Wallis with Cliff's delta and Holm correction; growth curves over individuals, time points and groups with fold change.
- **Provenance.** `manifest.json` with the md5 of every input, model identifier and weight hash, all parameters, library versions, GPU and a step log; a single-file `report.html` that opens with a double click.
- **Assistant.** Six MCP tools (`list_models`, `analyze_images`, `count_organoids`, `compare_groups`, `growth_curves`, `run_summary`), an `organoid-analysis` skill encoding the protocol (confirm organ, pixel size and goal, choose tools, verify, report in a fixed format; no micrometres without calibration, no recomputation in Python), a permission gatekeeper, per-account memory, spending limits, and an `ANTHROPIC_BASE_URL` path to open-model gateways.

</details>

## Architecture

```mermaid
flowchart LR
  user["Bench scientist<br/>one sentence"] --> ui["Web / terminal UI"]
  ui -->|prompt| asst["Assistant<br/>Claude Agent SDK"]
  skill["Analysis skill<br/>confirm, tools, verify"] -.->|protocol| asst
  gate["Permission gate<br/>blocks secrets and self-written code"] -.->|allow / deny| asst
  asst -->|tool calls| mcp["MCP server<br/>6 tools"]
  subgraph toolkit["orgalyst toolkit (deterministic, no language model)"]
    cli["CLI<br/>analyze, count, track"]
    seg["Segmenter<br/>Cellpose, organ weights"]
    det["Detector<br/>YOLO11m, calibrated"]
    morph["Morphometry + QC"]
    stats["Statistics + growth"]
    rep["Report builder<br/>single-file HTML"]
    run[("Run directory<br/>manifest, tables, masks")]
    w[("Weights<br/>Hugging Face")]
  end
  mcp --> cli
  cli -->|analyze| seg
  cli -->|count| det
  seg -->|masks| morph
  morph -->|features| stats
  stats -->|tables| rep
  rep -->|report + provenance| run
  run -->|run_dir| mcp
  w -.-> seg
  w -.-> det
```

The command line and the MCP server share one code path, so both ways of using the system produce identical numbers. The assistant can enter the toolkit only through the six tools.

<img src="docs/assets/architecture.gif" alt="Guided walk through the Orgalyst architecture diagram: the main path from the scientist's sentence to the report, then the guardrails around the assistant" width="900">

The diagram above is generated from this repository with [archify](https://github.com/tt-a1i/archify): every node carries a verified link to its source file at a pinned commit, and the three guided views walk through the main analysis path, the toolkit-only path that needs no language model, and the guardrails that keep the assistant on the validated pipeline. Open [`docs/orgalyst.architecture.html`](docs/orgalyst.architecture.html) for the interactive version (focus, upstream and downstream reach, light and dark theme, PNG and SVG export); the authored source is [`docs/orgalyst.architecture.json`](docs/orgalyst.architecture.json).

## Demo videos

| | English | 中文 |
|---|---|---|
| Demo: a session in the web interface | [English narration, 3:17](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_demo_en.mp4) | [中文配音，3:43](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_demo.mp4) |
| Architecture walkthrough | [English narration, 1:38](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_architecture_en.mp4) | [中文配音，1:36](https://huggingface.co/XiaoyanLi/orgalyst-weights/resolve/main/demo/orgalyst_architecture_zh.mp4) |

<img src="docs/assets/demo.gif" alt="A real session in the web interface: the user asks for an analysis of four intestinal organoid images, the assistant plans, calls the toolkit and reports" width="900">

A web instance was open to the competition reviewers during the review period; it is no longer online, so the videos above and Appendix A of the technical report are the way to see the assistant at work. To run it yourself, see [Run the assistant](#run-the-assistant).

## Quick start

```bash
git clone https://github.com/xiaoyanLi629/orgalyst && cd orgalyst
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # install torch for your CUDA version first if needed (see scripts/setup_env.sh)
bash scripts/download_weights.sh         # ~200 MB from Hugging Face; add --mirror in mainland China
export CELLPOSE_LOCAL_MODELS_PATH=$PWD/weights/cellpose ORGALYST_ROOT=$PWD

# 1) segmentation + morphometry + report for any folder of bright-field images
python -m orgalyst analyze --organ intestine --images /path/to/images --out runs --name demo
#    → runs/demo_<id>/{report.html, manifest.json, tables/features.csv, tables/summary.json, masks/, overlays/}

# 2) counting only (detector, calibrated threshold)
python -m orgalyst count --organ lung --images /path/to/images --out runs

# 3) physical units, QC and growth curves
python -m orgalyst analyze --organ brain --images DIR --pixel-size 3.1646 --qc --meta meta.csv --out runs --name growth
python -m orgalyst track --run runs/growth_<id> --meta meta.csv
```

Organs: `brain`, `intestine`, `pdac` and `colon` for segmentation; `intestine`, `brain` and `lung` for detection; `generic` when the organ is unknown.

Docker: `docker build -t orgalyst . && docker run --gpus all -v /path/to/images:/data -v $PWD/runs:/runs -v $PWD/weights:/app/weights orgalyst analyze --organ intestine --images /data --out /runs`

### Run the assistant

The assistant path needs an Anthropic API key (the final 12-task benchmark run cost 4.51 USD). The toolkit path above needs none.

```bash
cd agent && bash install.sh                         # .venv with claude-agent-sdk, fastapi …
cp config.example.yaml config.yaml                   # mcp_servers already points at ../orgalyst/mcp_server.py
mkdir -p ~/.config/bioagent && printf 'ANTHROPIC_API_KEY=sk-ant-...\n' > ~/.config/bioagent/.env && chmod 600 ~/.config/bioagent/.env
./bioagent.sh --user demo                            # terminal edition; type /auto auto to skip per-call confirmation
bash scripts/bioagent-web.sh                         # web edition (multi-account)
```

See [`agent/README.md`](agent/README.md) for the permission model, the skill and the open-model gateway path.

## Results

All numbers are on OrgLine test sets and reproduce from the scripts below; every table in the technical report maps to a file in [`results/`](results/).

<table>
<tr><td valign="top">

**Segmentation, instance AP50**

| Organ (test images) | cyto3 zero-shot | Fine-tuned + default diameter strategy |
|---|---:|---:|
| brain (240) | 0.005 | **0.967** |
| intestine (12) | 0.544 | **0.812** |
| colon (10) | 0.405 | **0.815** |
| pdac (20) | 0.419 | **0.591** |

</td><td valign="top">

**Counting by detection, joint YOLO11m**

| Organ | mAP50 | Count MAPE, 0.25 → calibrated |
|---|---:|---:|
| intestine | 0.948 | 0.262 → 0.207 |
| brain | 0.995 | 0.018 → 0.004 |
| lung | 0.936 | 0.235 → 0.168 |

</td></tr>
</table>

- **Agreement with expert annotation** (brain test set, 240 images): an organoid was found in 237 images; across those, Spearman ρ is 0.963 and the median relative error is 1.9 %, with 93 % of the 237 within 10 %.
- **Cross-organ generalisation is limited.** Trained on three organs and tested on the fourth, AP50 is 0.15 to 0.47 even with the ground-truth diameter supplied, which is why weights are organ-specific. Fine-tuned **Cellpose-SAM** matches but does not beat fine-tuned cyto3 at 50 times the weight size, so it is kept only as a comparison.
- **QC flags are informative but not exhaustive.** Wrong instances are 3.5 to 6.8 times as common among flagged instances as among the rest, but the flags capture only 7 to 12.5 % of all wrong instances: a hint, not a filter.
- **End-to-end agent benchmark.** Twelve natural-language tasks were judged automatically against command-line reference values. All 12 passed, at 99 s and 9.9 tool calls per task on average (Claude backend, full re-run after the analysis skill and the code guard were added; the first run also passed 12 of 12).

<p align="center"><img src="docs/assets/gallery_en.jpg" alt="Twelve unselected test images: segmentation on brain, intestine, pdac and colon, detection counting on lung" width="900"></p>

<details>
<summary><b>Reproduce every table</b></summary>

```bash
bash scripts/download_orgline.sh && bash scripts/extract_orgline.sh   # OrgLine raw data (~25 GB)
python scripts/prepare_data.py                                          # → data/processed (8-bit PNG, uint16 masks, YOLO labels)
bash scripts/run_e1_zeroshot.sh; bash scripts/run_e1_finetune.sh        # E1 zero-shot / per-organ fine-tuning
bash scripts/run_e1_crossorgan2.sh                                      # E1 joint and leave-one-organ-out
bash scripts/run_e2_det.sh; python scripts/calibrate_det_conf.py        # E2 detection + threshold calibration
python scripts/e3_consistency.py                                        # E3 agreement with expert areas
python scripts/e4_qc_eval.py; python scripts/bench_timing.py            # E4 QC evaluation, timing
bash scripts/run_cpsam_ft.sh                                            # Cellpose-SAM comparison (separate env: scripts/setup_cellpose4.sh)
bash scripts/e5_prepare.sh; python scripts/run_agent_tasks.py           # E5 agent benchmark (needs agent/ and an API key)
```

Expected wall time on one RTX 5090 D: data preparation 15 min, E1 fine-tuning 2.5 h, cross-organ 3 h, E2 4.5 h, E3 10 min, E5 25 min (the technical report estimates about 6 USD of API usage; the final run in `results/e5_agent_tasks_claude_v2.json` cost 4.51 USD).

</details>

## Repository layout

```text
orgalyst/     toolkit: config (model registry, calibrated thresholds) · segment · detect · morphometry · qc · compare · track · overlay · run · report · cli · mcp_server
scripts/      data preparation, experiments E1–E5, weight and data download, figure and document builders
results/      every experiment result (json / csv) referenced by the report
docs/         technical report (EN / 中文, HTML + PDF) · Kaggle writeup · design document · interactive pipeline animation · architecture diagram (archify) · assets
agent/        the assistant (Claude Agent SDK + MCP + permission gatekeeper + web UI) with the organoid-analysis skill; no accounts or secrets
e5/           reference values for the agent benchmark (data drawn from OrgLine by scripts/e5_prepare.sh)
weights/      not in git; fetched by scripts/download_weights.sh
```

## Documents

| | English | 中文 |
|---|---|---|
| Technical report (18 pages of main text + appendix) | [HTML](docs/technical_report_en.html) · [PDF](docs/technical_report_en.pdf) | [HTML](docs/technical_report.html) · [PDF](docs/technical_report.pdf) |
| Kaggle writeup | [HTML](docs/kaggle_writeup_en.html) · [PDF](docs/kaggle_writeup_en.pdf) · [Markdown](docs/kaggle_writeup_en.md) | [HTML](docs/kaggle_writeup_zh.html) · [PDF](docs/kaggle_writeup_zh.pdf) · [Markdown](docs/kaggle_writeup_zh.md) |
| Design document | n/a | [HTML](docs/design.html) |
| Interactive pipeline animation | n/a | [HTML](docs/orgalyst_scene.html) |
| Architecture diagram (interactive, generated with archify) | [HTML](docs/orgalyst.architecture.html) · [JSON source](docs/orgalyst.architecture.json) | n/a |

## Limitations

Recall on pancreatic cancer organoids is about one half (dense small instances from a different instrument). Only the brain dataset has a pixel calibration, so other organs are reported in pixels. The intestine and colon test sets are small (12 and 10 images). Cross-organ transfer is weak, so an unregistered organ gets only the generalist model and an explicit low-accuracy notice; lung organoids are counted, not segmented. The agent path was evaluated on one backend and twelve tasks. In two early demonstrations the assistant went beyond its protocol and re-measured images with its own code; we added a hard block for segmentation code to the permission gatekeeper and re-ran the full benchmark, reported as-is in section 8 of the technical report.

The technical report accompanies a competition entry and has not been peer reviewed. The numbers are our own results on public test sets.

## Team

**Orgalyst Lab**: Xiaoyan Li (AI, computer vision and LLM applications; project lead) · Liwen Xu and Xuzheng Fu (biology: organoid culture and morphological interpretation) · Cuicui Jiang (AI: large language models, agent architecture and orchestration) · Rumei Yang (biology: organoid analysis). Two members come from AI and computer science, three from biology.

Claude Code was used as a coding assistant during development; all code, documents and experiments were reviewed by the authors.

## Licence and citation

Code: MIT. Data: OrgLine, CC-BY-4.0 (not redistributed; downloaded from Zenodo by script). Weights derive from Cellpose cyto3 (BSD-3) and Ultralytics YOLO11 (AGPL-3.0) and are hosted at [XiaoyanLi/orgalyst-weights](https://huggingface.co/XiaoyanLi/orgalyst-weights). The fine-tuned YOLO weights inherit the AGPL-3.0 terms of their base model.

```bibtex
@misc{orgalyst2026,
  title  = {Orgalyst: a conversational analysis system for organoid bright-field images},
  author = {Li, Xiaoyan and Xu, Liwen and Fu, Xuzheng and Jiang, Cuicui and Yang, Rumei},
  year   = {2026},
  note   = {AI4S Open Innovation: AI for Life Science, 5th Pazhou Algorithm Competition},
  url    = {https://github.com/xiaoyanLi629/orgalyst}
}
```

<details>
<summary><b>中文简介</b></summary>

**Orgalyst：类器官明场图像的对话式智能分析系统。** 下层是一个不依赖大模型的工具包：按器官加载专用的 Cellpose 分割权重并选择直径策略，YOLO 检测计数（阈值按器官标定），形态测量，两级质控，组间统计，生长曲线，单文件 HTML 报告，以及记录输入哈希、权重哈希、参数与版本的运行清单。上层是基于 Claude Agent SDK 的对话式助手，通过六个 MCP 工具调用工具包，按写成 skill 的标准流程工作：确认器官、像素尺寸与目的，选工具，核对返回，固定格式汇报；没有像素尺寸时绝不给微米数字，所有数字都由工具算出。

全部实验在公开的 OrgLine 数据集上完成。按器官微调后分割 AP50 在脑、肠、结肠上达到 0.967 / 0.812 / 0.815（零样本 0.005 / 0.544 / 0.405）；三器官联合 YOLO11m 检测 mAP50 0.936–0.995；脑类器官 240 张图中检出 237 张，其自动面积与专家标注 Spearman 0.963、中位相对误差 1.9%；12 个自然语言任务的端到端测试 12/12 通过。上手、复现与文档见上文，技术报告中文版在 `docs/technical_report.html`（PDF 同目录），Kaggle Writeup 中文版在 `docs/kaggle_writeup_zh.md`。

</details>
