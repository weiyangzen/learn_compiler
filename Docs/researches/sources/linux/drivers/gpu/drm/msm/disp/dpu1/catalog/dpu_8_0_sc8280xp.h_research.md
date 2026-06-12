# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_0_sc8280xp.h

## Purpose

This header describes the Qualcomm SC8280XP DPU catalog for MDSS core version 8.0. It targets a larger display subsystem with six CTLs, eight SSPPs, six layer mixers, four DSPPs, six pingpong blocks, three merge-3D blocks, six DSC slices, and a broad DP/DSI interface set.

## Important APIs/Data Structures

- `sc8280xp_dpu_caps` enables source split, dim layer, idle PC, 3D merge, 5120 max line width, and eleven blend stages.
- `sc8280xp_mdp` supplies top-level register layout and clock gates for VIG/DMA pipes and REG_DMA.
- Hardware arrays define CTL, VIG/DMA SSPP, LM/DSPP, pingpong, merge-3D, DSC, and interface resources.
- `sc8280xp_intf` is especially important: it lists DSI0/DSI1 plus many DP interfaces and MST pairings.
- `sc8280xp_perf_data` sets high bandwidth ceilings and SC8180X/SC7180 QoS LUT references.
- `dpu_sc8280xp_cfg` exports the catalog to the DPU driver.

## Control Flow

The file is declarative and does not execute code. Driver control flow enters it indirectly when the platform's compatible string selects `dpu_sc8280xp_cfg`; later atomic check, encoder mode set, IRQ setup, and perf code query the arrays.

## Dependencies

It depends on shared DPU catalog type definitions, block IDs, interrupt-register macros, feature masks, and sub-block descriptors such as `dpu_vig_sblk_qseed3_3_0`, `sdm845_lm_sblk`, `sc7280_pp_sblk`, `dsc_sblk_0`, and `dsc_sblk_1`. It also references `sdm845_vbif`, `dpu_cdm_5_x`, and QoS tables including `sc8180x_qos_linear` and `sc8180x_qos_macrotile`.

## Integration Points

The exported config feeds DPU KMS initialization and the resource manager. Encoder topology code uses the interface, pingpong, merge-3D, and DSC entries for DP/DSI, DSC merge, and split-display layouts. CRTC mode validation uses the caps line width and 3D-merge capability. Perf code uses the bandwidth and QoS data for atomic checks and clock/interconnect voting.

## Risks

Large multi-interface catalogs are sensitive to controller-ID mismatches, especially DP MST comments and interface pairings. The `intf_8` comment says it pairs with itself, which may be a typo and should be treated carefully when diagnosing MST topology. This file has no WB table, unlike several neighboring catalogs, so writeback expectations must come from the actual configured resource set. Incorrect DSC slice/base pairing could break compressed high-resolution modes.

## Test/Build Signals

Signals include successful DPU driver build, platform probe on SC8280XP, DP and DSI connector enumeration, MST validation across the listed DP interfaces, DSC modes using up to six DSC entries, atomic resource allocation for six mixers, vblank/underrun interrupts on all active interfaces, and perf checks against `max_bw_high = 18200000`.
