# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_3_sdm630.h

## Purpose
`dpu_3_3_sdm630.h` defines the SDM630 MDSS 3.3 DPU catalog. It captures a smaller source-split-capable topology with two mixers, one DSPP, two pingpong blocks, and two interfaces.

## Important APIs and Data Structures
The exported object is `dpu_sdm630_cfg`. It references `sdm630_dpu_caps`, `sdm630_mdp`, five CTLs, four SSPPs, two LMs, one DSPP, two pingpong blocks, two INTF entries, `msm8998_vbif`, `dpu_cdm_1_x_4_x`, and `sdm630_perf_data`.

## Control Flow
The header is data-only. Selection of `dpu_sdm630_cfg` during probe gives generic DPU code the available block inventory; atomic commits then reserve blocks from this constrained set for the requested display topology.

## Dependencies
It depends on DPU catalog structs and constants, MSM8998 VBIF and QoS tables, shared SSPP/LM/DSPP/pingpong sub-blocks, IRQ macros, DSI controller identifiers, and `dpu_cdm_1_x_4_x`.

## Integration Points
The file integrates source split, dim layer, idle-PC, and 3D-merge capability flags with a low-resource SDM630 layout. It exposes two display interfaces and two mixer/pingpong paths to the DRM encoder/resource manager layers.

## Risks
The capability flags can imply advanced behavior even though no DSC, WB, CWB, or explicit merge array is present. Resource allocation must respect the limited mixer and DSPP count. `max_linewidth` uses `DEFAULT_DPU_LINE_WIDTH`, narrower than output-line-width catalogs.

## Test and Build Signals
Build signals include successful inclusion with shared MSM8998-era symbols. Runtime signals include SDM630 probe, two-output coverage where supported, source-split rejection or allocation correctness, no attempts to use absent DSC/WB resources, and bandwidth validation around `4100000`.
