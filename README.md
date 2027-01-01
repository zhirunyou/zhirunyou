### Zhirun You

Software and systems engineer focused on distributed AI training/inference infrastructure, hardware/Linux systems diagnostics, and cloud backend reliability (Python, C/C++, PyTorch, Linux).

---

#### Selected Merged Open-Source Contributions

| Repository | PR | Engineering Scope |
| :--- | :--- | :--- |
| **NVIDIA-NeMo/Automodel** | [#5495](https://github.com/NVIDIA-NeMo/Automodel/pull/5495) | Fixed MoE router unselected-group bias in `Gate._route_scores` via `-inf` masking and empty-batch guards across DeepSeek-V3/V3.2 and GLM-4.5 model families. |
| **microsoft/PyRIT** | [#5556](https://github.com/microsoft/PyRIT/pull/5556) | Unified credential-header scrubbing across `HTTPTarget` fingerprints, `LiteLLMChatTarget` identifiers, and cross-origin redirects to prevent secret leakage. |
| **Tencent/AngelSlim** | [#462](https://github.com/Tencent/AngelSlim/pull/462) | Added BF16/FP8-safe quantization metrics, streaming PTQ error diagnostics across six quantizers, and pre-destroy Rank-0 distributed report export. |
| **Tencent/AngelSlim** | [#442](https://github.com/Tencent/AngelSlim/pull/442), [#456](https://github.com/Tencent/AngelSlim/pull/456) | Eliminated DeepSpeed ZeRO-3 / FSDP collective deadlocks, non-rank-0 QAT scale desyncs, and KV-scale/fake-save export hazards, backed by multi-process PyTorch Gloo tests. |
| **Tencent/AngelSlim** | [#457](https://github.com/Tencent/AngelSlim/pull/457) | Fixed Eagle3 speculative decoding multi-device `KVCache` segment mapping, `cat(dim)` parity, CPU offload return semantics, and `head_dim` fallback. |

---

#### Publications & Academic Service

- **Oral Presentation**, *2025 SIAM Annual Meeting* — [A New Simulation Method of Wishart Multivariate Stochastic Volatility Model](https://meetings.siam.org/sess/dsp_talk.cfm?p=148244) (Independent Author; exact C++ stochastic simulation and convergence verification).
- **First Author**, *International Review of Economics and Finance (Elsevier), Oct 2025* — [Equity Duration in China: A Deep Learning Approach](https://www.sciencedirect.com/science/article/pii/S1059056025007142).
- **Peer Reviewer**: *Chaos: An Interdisciplinary Journal of Nonlinear Science* (AIP Publishing / SCI); Invited Technical Book Reviewer, *World Scientific Publishing*.

---

#### Links

- [LinkedIn](https://www.linkedin.com/in/zhirun-you)
