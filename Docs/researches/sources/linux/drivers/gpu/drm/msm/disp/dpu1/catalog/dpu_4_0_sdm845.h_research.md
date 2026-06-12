# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_0_sdm845.h

## Purpose
`dpu_4_0_sdm845.h` defines the SDM845 MDSS 4.0 DPU catalog. It is a major shared reference catalog for later files, describing source split, dim layer, idle-PC, 3D merge capability, four DSPPs, four DSC blocks, and SDM845 VBIF/performance data.

## Important APIs and Data Structures
The exported object is `dpu_sdm845_cfg`. It references `sdm845_dpu_caps`, `sdm845_mdp`, five CTLs, eight SSPPs, four LMs, four DSPPs, four pingpong blocks, four DSC entries, four INTF entries, `sdm845_vbif`, `dpu_cdm_1_x_4_x`, and `sdm845_perf_data`.

## Control Flow
The file provides static initialization data. DPU probe consumes `dpu_sdm845_cfg`, and atomic modeset resource management uses the arrays to allocate SSPPs, LMs, DSPPs, pingpong blocks, DSC encoders, and output interfaces.

## Dependencies
It depends on common catalog types, SDM845 shared sub-block descriptors, feature masks, IRQ macros, interface controller IDs, QoS LUTs, `sdm845_vbif`, and `dpu_cdm_1_x_4_x`.

## Integration Points
This catalog is directly integrated through its own exported config and indirectly because nearby catalogs such as SDM670 reuse SDM845 CTL, pingpong, interface, caps, MDP, perf, and VBIF definitions. It provides compression through DSC and several display endpoints through INTF entries.

## Risks
Because SDM845 structures are reused by related SoCs, changing shared arrays can affect more than SDM845. The feature set is broad but lacks later explicit merge_3d arrays, so generation-specific assumptions must be avoided. DSC and interface IRQ mapping mistakes would affect compressed or secondary display paths.

## Test and Build Signals
Signals include clean compilation, SDM845 probe, multi-plane composition, four-DSPP color path coverage, DSC modes, all advertised interfaces, and runtime behavior within `max_bw_low/high = 6800000`.
