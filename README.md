<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Yiwen Zhu (Evan) — Reinforcement Learning & AI Researcher" src="./assets/header-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://openreview.net/forum?id=9KIvyH3L7c"><img src="https://img.shields.io/badge/NeurIPS_2025-OpenReview-8C1B13?style=flat-square" alt="NeurIPS 2025 OpenReview" /></a>
  <a href="https://www.ijcai.org/proceedings/2024/633"><img src="https://img.shields.io/badge/IJCAI_2024-Proceedings-005A9C?style=flat-square" alt="IJCAI 2024 Proceedings" /></a>
  <a href="https://arxiv.org/abs/2405.08638"><img src="https://img.shields.io/badge/arXiv-2405.08638-B31B1B?style=flat-square" alt="arXiv 2405.08638" /></a>
</p>

---

### Research Interests

I study **Reinforcement Learning** and **Decision-Making under Uncertainty**, focusing on making reward learning and policy optimization more reliable, sample-efficient, and resilient under distribution shift:

- **Preference-Based RL & RLHF** — reward model generalization, out-of-distribution robustness, and active preference querying
- **Policy Optimization & Exploration** — directional uncertainty estimation and experience resampling in ensemble RL
- **Continuous Control & Embodied Decision-Making** — bridging principled RL algorithms with complex control and real-world feedback

---

### Selected Publications

> **Improving Reward Models with Proximal Policy Exploration for Preference-Based Reinforcement Learning**  
> **Yiwen Zhu**, Jinyi Liu, Pengjie Gu, Yifu Yuan, Zhenxing Ge, Wenya Wei, Zhou Fang, Yujing Hu, Bo An  
> ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-Poster-1F4E79?style=flat-square)
> [![Paper](https://img.shields.io/badge/Paper-OpenReview-8C1B13?style=flat-square)](https://openreview.net/forum?id=9KIvyH3L7c)
> [![Code](https://img.shields.io/badge/Code-PPE-24292F?style=flat-square&logo=github)](https://github.com/yiwenzhu-evan/PPE)
> [![Demos](https://img.shields.io/badge/Demos-Human_Feedback-0F766E?style=flat-square)](https://github.com/yiwenzhu-evan/Demos)  
> *Addresses preference-buffer distributional mismatch in PbRL via proximal-policy extension and mixture distribution querying, improving reward accuracy and feedback efficiency on DMControl and MetaWorld.*

> **vMFER: Von Mises-Fisher Experience Resampling Based on Uncertainty of Gradient Directions for Policy Improvement**  
> **Yiwen Zhu**, Jinyi Liu, Wenya Wei, Qianyi Fu, Yujing Hu, Zhou Fang, Bo An, Jianye Hao, Tangjie Lv, Changjie Fan  
> ![IJCAI 2024](https://img.shields.io/badge/IJCAI_2024-Main_Track-1F4E79?style=flat-square)
> [![Paper](https://img.shields.io/badge/Paper-IJCAI-005A9C?style=flat-square)](https://www.ijcai.org/proceedings/2024/633)
> [![arXiv](https://img.shields.io/badge/arXiv-2405.08638-B31B1B?style=flat-square)](https://arxiv.org/abs/2405.08638)
> [![Code](https://img.shields.io/badge/Code-vMFER-24292F?style=flat-square&logo=github)](https://github.com/yiwenzhu-evan/VMFER)  
> *Quantifies critic gradient disagreement on the hypersphere via the Von Mises-Fisher distribution to resample reliable transitions and stabilize policy improvement.*

---

### Open-Source Highlights

| Repository | Venue / Scope | Overview |
| :--- | :---: | :--- |
| **[PPE](https://github.com/yiwenzhu-evan/PPE)** | `NeurIPS 2025` | Official implementation of *Proximal Policy Exploration* for Preference-Based RL (PEBBLE / QPA backbones, DMControl & MetaWorld). |
| **[VMFER](https://github.com/yiwenzhu-evan/VMFER)** | `IJCAI 2024` | Official PyTorch implementation of *Von Mises-Fisher Experience Resampling* integrated with TD3 on MuJoCo benchmarks. |
| **[Demos](https://github.com/yiwenzhu-evan/Demos)** | `Video Demos` | Side-by-side human-feedback rollout and query-selection recordings comparing PPE against QPA. |

---

<p align="center">
  <sub>Open to research discussions and collaborations on Reinforcement Learning, RLHF / Reward Modeling, and Embodied AI.</sub>
</p>
