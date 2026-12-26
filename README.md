![Timofei Monarhovich — ML systems and C++ engineering](assets/header.svg)

<h3>Informatics student · Belarusian State University (FAMCS)<br>
ICPC Northern Eurasia Finals 2026 — Diploma (team)<br>
<a href="https://t.me/TimofeiM"><img src="assets/telegram.svg" width="124" height="32" alt="Telegram"></a> <a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=timspam556%40gmail.com"><img src="assets/gmail.svg" width="100" height="32" alt="Gmail"></a></h3>

## Selected engineering work

### <img src="assets/selfplay.svg" width="28" alt="Search tree"> [SelfPlay Lab](https://github.com/timspam556-debug/SelfPlay-Lab) · `C++17 + PyTorch`

Search-guided reinforcement learning with batched neural inference and native PUCT. **2.17×** native/Python median throughput ratio at 32 concurrent games in a CPU replication; paired training examples matched exactly.<br>
[Replication results](https://github.com/timspam556-debug/SelfPlay-Lab/blob/main/experiments/portfolio_cpu/README.md) · [Windows CPU experiments](https://github.com/timspam556-debug/SelfPlay-Lab/blob/main/experiments/windows_cpu/README.md)

### <img src="assets/ledger.svg" width="28" alt="Transaction journal"> [LedgerForge](https://github.com/timspam556-debug/LedgerForge) · `C++20`

Educational transaction engine: atomic transfers, stable request IDs, checksummed WAL and crash recovery. **6,553 attempts/s** median at group cap 32 in a mixed synthetic single-caller workload; not a production benchmark.<br>
[Benchmark evidence](https://github.com/timspam556-debug/LedgerForge/blob/main/benchmarks/README.md) · [Linux / Windows CI](https://github.com/timspam556-debug/LedgerForge/actions/runs/51970667423)

## Applied ML & infrastructure

<img src="assets/echo.svg" width="24" alt="Heart segmentation"> **[Echo Assistant](https://github.com/timspam556-debug/Echo-Assistant)** — Human-in-the-loop segmentation: interactive mask correction, temporal review and checked export. Research prototype, not a diagnostic tool.<br>
[Synthetic GUI demo](https://github.com/timspam556-debug/Echo-Assistant/blob/main/docs/demo/synthetic-gui-workflow.png) · [Research weights](https://github.com/timspam556-debug/Echo-Assistant/blob/main/models/README.md)

<img src="assets/fraud.svg" width="24" alt="Risk screening"> **[Fraud Detection System](https://github.com/timspam556-debug/Fraud-Detection-System)** — Time-aware, cost-sensitive decisions in three retrospective chronological test windows; separate calibration, thresholds and manual-review capacity.<br>
[Rolling validation report](https://github.com/timspam556-debug/Fraud-Detection-System/blob/main/docs/retrospective-validation.md) · [Experiment provenance](https://github.com/timspam556-debug/Fraud-Detection-System/blob/main/docs/experiment-provenance.md)

<img src="assets/flux.svg" width="24" alt="Microbatch queue"> **[FluxServe](https://github.com/timspam556-debug/FluxServe)** — Overload-aware batching: 1.12M attempted requests in 112 measured CPU scenario runs; rejection rates and successful-request tail latency reported separately.<br>
[Tail-latency experiment](https://github.com/timspam556-debug/FluxServe/blob/main/docs/tail-benchmark.md) · [ONNX adapter validation](https://github.com/timspam556-debug/FluxServe/blob/main/docs/onnx-digits.md)

<img src="assets/search.svg" width="24" alt="Document retrieval"> **[Semantic Search Engine](https://github.com/timspam556-debug/Semantic-Search-Engine)** — Matched-pool reranking: NDCG@10 **0.692 → 0.712** on 298 retrospective SciFact queries; paired bootstrap and overlap audit.<br>
[Clean SciFact evaluation](https://github.com/timspam556-debug/Semantic-Search-Engine/blob/main/docs/scifact-neural-clean.md)

## Technical stack

**Systems** · C++17/20 · CMake · Git · Docker<br>
**ML** · Python · PyTorch · scikit-learn · SQL<br>
Open to ML engineering and C++ development opportunities.
