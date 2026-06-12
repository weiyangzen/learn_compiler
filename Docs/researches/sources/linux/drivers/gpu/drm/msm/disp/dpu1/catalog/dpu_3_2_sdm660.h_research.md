# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_2_sdm660.h

## Purpose
`dpu_3_2_sdm660.h` defines the SDM660 MDSS 3.2 DPU catalog. It describes a midrange source-split topology with four mixers, two DSPPs, two DSC blocks, and three display interfaces.

## Important APIs and Data Structures
The exported object is `dpu_sdm660_cfg`. It references `sdm660_dpu_caps`, `sdm660_mdp`, five CTLs, five SSPPs, four LMs, two DSPPs, four pingpong blocks, two DSC blocks, three INTF entries, `msm8998_vbif`, `dpu_cdm_1_x_4_x`, and `sdm660_perf_data`.

## Control Flow
There are no functions in the header. DPU probe consumes `dpu_sdm660_cfg`, while modeset paths use its arrays to choose SSPPs, pair mixers, configure pingpong and DSC blocks, and route output to the listed interfaces.

## Dependencies
The file depends on shared DPU catalog definitions, SDM660-specific or reused sub-block descriptors, IRQ macros, DSI/DP controller IDs as applicable, MSM8998 VBIF, shared QoS tables, and `dpu_cdm_1_x_4_x`.

## Integration Points
It integrates source split, dim layer, idle power collapse, and 3D merge capability flags with a smaller SSPP count than MSM8998. The three interfaces and two DSC blocks define the external display and compression surface available to the generic DPU encoder code.

## Risks
The topology has four mixers but only five SSPPs, so plane allocation pressure can appear earlier than on high-end catalogs. Shared MSM8998 VBIF and QoS tables must match SDM660 behavior. Incorrect interface count or DSC mapping can break only compressed or secondary-output modes.

## Test and Build Signals
Signals include clean build, SDM660 DPU probe, source-split composition, DSC modes, all three interfaces, correct pingpong IRQs, and bandwidth behavior around `max_bw_low/high = 6600000` with `min_core_ib = 3100000`.
