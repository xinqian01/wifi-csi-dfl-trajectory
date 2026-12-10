# wifi-csi-dfl-trajectory
Device-free dynamic-target localization and trajectory organization with WiFi CSI: single-target per-frame fingerprinting and multi-target set-output organization on a 18-link USRP testbed with motion-capture ground truth.

WiFi-CSI Device-Free Dynamic-Target Localization and Trajectory Organization
基于 WiFi-CSI 的设备无关动态目标定位与轨迹组织
Release status / 发布状态The code and dataset in this repository are currently under preparation and will be publicly released after the associated paper is published.本仓库的代码与数据集正在整理中，将在论文正式发表后公开上传。
Overview
This repository will accompany the paper "Device-Free Localization and Trajectory Organization of Dynamic Targets with WiFi-CSI" (基于 WiFi-CSI 的设备无关动态目标定位与轨迹组织).
The study covers two parallel pipelines on the same hardware and evaluation protocol:
Single-target per-frame fingerprint localization — static grid regression (42 points, median 27 mm) and free-walking dynamic localization (three-batch pool median 77 mm, area-normalized 1.2%), further evaluated on unseen batches and object-perturbation batches.
Multi-target trajectory organization — set-valued outputs (1-4 walking targets) organized by a mechanism chain (set supervision -> temporal organization -> population routing -> output protocol), with per-block failure criteria and applicability bounds reported as a switchable component.
Testbed / 实验平台
5x USRP-2953R, 5.24 GHz, 802.11n HT40, 1 TX / 9 RX in 2 slots -> 18 CSI links (amplitude only)
Reference: 90 fps optical motion capture (NOKOV), millimetre-level ground truth
1 static batch + 12 dynamic batches (1-4 targets), time-block train/test splits, plus a held-out cross-session batch (B6)
Planned contents / 计划开源内容
Item
Contents
Code
Front-end training/evaluation (single-target SA-Trans; multi-target 18-link MLP), deployment chain (median filter -> association -> RTS), evaluation with perm-MAP / median / OSPA metrics
Dataset
Raw CSI amplitude streams, synchronized motion-capture trajectories, batch metadata (timestamps, splits, alignment offsets), sample-level labels
Tools
Window/trajectory inspection utilities and figure-reproduction scripts

Citation / 引用
BibTeX entries will be added upon publication. Please cite the accompanying paper when using this resource.
Contact
For inquiries before the public release, please contact the authors via the paper's correspondence channel.
