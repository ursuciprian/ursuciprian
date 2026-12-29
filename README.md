# Hi, I'm Ciprian 🐻 👋

I'm a cloud platform architect based in Iași, Romania, working in financial technology. Alongside cloud architecture, I do hands-on engineering work on AI and LLMs — model serving, RAG pipelines, inference optimization, and evaluation/security tooling. My background is in production support, networking, and DevOps, and I still write Terraform, build pipelines, and troubleshoot deployments.

I like a good architecture diagram. I like it even more when it matches what's actually deployed.

## Cloud and platform engineering

I help design and run an AWS platform spanning more than 60 accounts. My work includes:

- Automating account provisioning and configuration with AWS Control Tower, AFT, and Terraform.
- Defining governance controls, security baselines, and shared services that engineering teams can use consistently.
- Designing cloud networks, including Transit Gateway, centralized egress, Direct Connect, and traffic inspection.
- Improving cloud cost visibility and allocation, including Kubernetes costs.
- Building deployment pipelines and observability tooling, and helping teams put architecture decisions into practice.

I've also worked across Azure, Kubernetes, ECS, and on-premises environments. I enjoy the planning and design work, but I want to see it through to a working deployment.

## Model serving, RAG, and AI security

Alongside cloud platform work, I build and optimize self-hosted LLM infrastructure, RAG pipelines, and evaluation gates for open-weight models. The goal is to serve multiple agents and engineering workflows with predictable latency, high concurrency, and verifiable output quality.

I spend a lot of time on prompt processing (PP), token generation (TG), KV-cache behavior, and concurrency tradeoffs across **vLLM**, **SGLang**, and **DeepInfer** — testing `NVFP4`/`FP8` quantization, multi-token prediction (MTP), speculative decoding, prefix caching, and multi-node tensor parallelism, paired with prompt-injection and PII redaction gates so fast throughput doesn't come at the expense of correctness or security.

Most of my hands-on testing runs on two NVIDIA DGX Sparks and an RTX 5090 (Blackwell). “Just one more benchmark” has become an unreliable estimate of when I'll finish.

## Projects

- [rai-lab](https://github.com/ursuciprian/rai-lab) ([HF Leaderboard](https://huggingface.co/spaces/ursuciprian/rai-eval-sec-leaderboard)): Romanian LLM evaluation and AI security suite (100 prompt-injection, GDPR/EU AI Act PII redaction, and reasoning probes × 3 runs + 108 diacritics pairs), Blackwell `vLLM` serving benchmarks, and 3-seed tokenizer/pretraining ablations.
- [Qwen4-35B-A3B on RTX 5090](https://github.com/ursuciprian/qwen4-35b-a3b-rtx-5090) and [DGX Spark](https://github.com/ursuciprian/qwen4-35b-a3b-dgx-spark): Blackwell (`sm_120a` / `sm_121a`) NVFP4 serving recipes with MTP and DFlash2 speculative decoding, measured throughput, and quality gates.
- [Qwen3.8-Flash-Next on two DGX Sparks (`TP=2`)](https://github.com/ursuciprian/qwen3.8-flash-next-dgx-spark-tp-2) and [one DGX Spark (`TP=1`)](https://github.com/ursuciprian/qwen3.8-flash-next-1x-dgx-spark): `vLLM` (`b12x`) and `SGLang` serving recipes with 4-token MTP and workload benchmarks.
- [DeepSeek-V4.1-Flash-1017 on two DGX Sparks](https://github.com/ursuciprian/DeepSeek-V4.1-Flash-1017-2x-DGX-Spark): `TP=2` serving over ConnectX-7 with DSpark drafts and NVMe Engram offloading.
- [reflex](https://github.com/ursuciprian/reflex): pre-execution risk and prompt-injection gate for AI coding agents.
- [hybrid-cls-v2](https://github.com/ursuciprian/hybrid-cls-v2): efficient KV-cache and fast-weight prefill experiments for coding and language workloads.
- [access-core](https://github.com/ursuciprian/access-core): a self-service VPN access and operations portal for OpenVPN.

I'm also building BenchTTY, a terminal UI for inference benchmarks and GPU telemetry, and working on tools that give coding agents access to session history, notes, and code graphs. Repeating a three-hour investigation is a poor use of anyone's afternoon.

## Get in touch

Happy to compare notes on cloud platforms, model serving, or something you've built.

[Hugging Face](https://huggingface.co/ursuciprian) · [LinkedIn](https://www.linkedin.com/in/ciprian-ursu) · [X](https://twitter.com/cipursu)
