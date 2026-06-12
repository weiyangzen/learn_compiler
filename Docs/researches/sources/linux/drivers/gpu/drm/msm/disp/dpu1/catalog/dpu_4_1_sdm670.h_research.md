# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_1_sdm670.h

## Purpose
`dpu_4_1_sdm670.h` defines the SDM670 MDSS 4.1 DPU catalog. It is a derivative catalog that reuses several SDM845 tables while overriding SSPP, LM, DSPP, and DSC resources to match SDM670.

## Important APIs and Data Structures
The exported object is `dpu_sdm670_cfg`. It references SDM845 shared caps, MDP, CTL, pingpong, INTF, perf, and VBIF data, while defining `sdm670_sspp` with five entries, `sdm670_lm` with four entries, `sdm670_dspp` with two entries, and `sdm670_dsc` with two entries. It uses `dpu_cdm_1_x_4_x`.

## Control Flow
The header is declarative. Probe selects `dpu_sdm670_cfg`; the common DPU code then combines reused SDM845 block tables with SDM670-specific block arrays. Modeset-time allocation must therefore honor a mixed catalog where counts point to both local and reused data.

## Dependencies
It depends strongly on `dpu_4_0_sdm845.h` symbols being visible to the catalog aggregation unit, plus shared DPU structs, feature masks, sub-block descriptors, `sdm845_vbif`, and `dpu_cdm_1_x_4_x`.

## Integration Points
The main integration point is reuse: SDM670 inherits SDM845 caps, CTLs, pingpong blocks, interfaces, MDP, perf, and VBIF while reducing or changing plane, mixer, DSPP, and DSC inventory. This keeps generic DPU code on the same MDSS 4.x path but with SDM670-specific resource limits.

## Risks
Reused arrays create hidden coupling: SDM845 edits can change SDM670 behavior. The lack of local CTL/pingpong/INTF arrays makes include order and symbol visibility important. Resource counts must align with the local arrays, or the resource manager may over-allocate compared with SDM670 hardware.

## Test and Build Signals
Build validation must include the catalog aggregation order so SDM845 symbols are defined before SDM670 uses them. Runtime signals include SDM670 probe, correct reduced SSPP/DSPP/DSC resource exposure, inherited interface behavior, DSC operation with two blocks, and no regressions from SDM845 shared table changes.
