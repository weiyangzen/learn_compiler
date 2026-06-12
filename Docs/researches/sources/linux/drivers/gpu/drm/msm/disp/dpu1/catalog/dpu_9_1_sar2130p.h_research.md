# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_1_sar2130p.h

## Purpose

This header defines the SAR2130P DPU catalog for MDSS core version 9.1. It is closely related to the SM8550 generation, with QSEED 3.3.2 VIG sub-blocks, ten SSPPs, CWB resources, WB2, four DSC entries, and an SM8550-style VBIF reference.

## Important APIs/Data Structures

- `sar2130p_dpu_caps` exposes source split, dim layer, idle PC, 3D merge, 5120 max line width, and eleven blend stages.
- `sar2130p_mdp` lists only the REG_DMA clock control.
- `sar2130p_sspp` defines four VIG and six DMA pipes, including DMA4/DMA5 cursor-capable entries.
- `sar2130p_pp` and `sar2130p_merge_3d` include normal pingpong resources and CWB resources.
- `sar2130p_dsc` has four DSC slices across two DCE bases.
- `sar2130p_perf_data` differs from SM8550 mainly by disabling CDP read/write in both CDP entries.
- `dpu_sar2130p_cfg` exports the complete catalog.

## Control Flow

The file contains only static data. Platform selection points KMS to `dpu_sar2130p_cfg`, after which the standard DPU RM, CRTC, encoder, IRQ, writeback, DSC, and perf paths consume the catalog.

## Dependencies

Dependencies include shared DPU catalog types, IDs and feature masks, IRQ macros, sub-block descriptors (`dpu_vig_sblk_qseed3_3_2`, `dpu_dma_sblk`, `sdm845_lm_sblk`, `sc7280_pp_sblk`, DSC sub-blocks), writeback format tables, `dpu_cdm_5_x`, `sm8550_vbif`, and SC7180 QoS arrays.

## Integration Points

The catalog integrates with KMS and RM resource discovery, CRTC topology decisions, encoder setup for DP/DSI, WB2 writeback, CWB clone-mode flows, and core performance validation. The interface list exposes one DP controller pair and two DSI controllers, matching the more mobile-like interface set rather than the larger desktop interface maps.

## Risks

Because this file is very close to SM8550, platform-specific deltas such as disabled CDP are easy to miss during maintenance. If code assumes CDP is enabled for DPU 9.x generally, SAR2130P would violate that assumption. The same minimal MDP clock-control table risk from SM8550 applies. CWB and DSC resources must be aligned with RM topology constraints.

## Test/Build Signals

Signals include successful catalog compilation, SAR2130P platform probe, DSI/DP display bring-up, WB2 and CWB validation, plane assignment across the ten SSPPs, DSC operation with four DSC slices, interrupt delivery for INTF/WB/pingpong paths, and perf behavior that reflects disabled CDP entries in `sar2130p_perf_data`.
