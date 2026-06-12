# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_2_glymur.h

## Purpose
`dpu_12_2_glymur.h` describes the Glymur DPU catalog for MDSS version 12.2. It captures a large display topology with many control, mixer, DSPP, DSC, CWB, and interface resources for the common MSM DPU driver.

## Important APIs and Data Structures
The exported object is `dpu_glymur_cfg`. It references `glymur_dpu_caps`, `glymur_mdp`, eight CTLs, ten SSPPs, eight LMs, eight DSPPs, ten pingpong blocks, four 3D merge blocks, eight DSC entries, one WB block, four CWB blocks, nine INTF entries, `sm8650_vbif`, `dpu_cdm_5_x`, and `glymur_perf_data`.

## Control Flow
This header contributes static initialization data only. DPU probe code selects `dpu_glymur_cfg`, validates counts, and later allocates hardware blocks from the arrays during atomic modeset planning. Control flow in the active driver depends on these declarations for deciding which SSPP, LM, DSPP, pingpong, merge, DSC, CWB, WB, and INTF blocks can be reserved together.

## Dependencies
The catalog depends on shared DPU hardware descriptors, IRQ macro definitions, feature masks, QoS LUT tables, CDP config structure layout, `dpu_cdm_5_x`, and `sm8650_vbif`. It also depends on controller identifiers for DSI and DP interfaces and on shared DSC sub-block descriptors.

## Integration Points
The nine interfaces are the standout integration surface: they expose multiple DSI and DP-facing display endpoints compared with smaller catalogs. The file also integrates color processing heavily through eight DSPPs, compression through eight DSC entries, and capture through CWB plus writeback. The capabilities enable source split, dim layer, idle power collapse, and 3D merge.

## Risks
Large resource counts make array/count mismatches and duplicated logical IDs particularly risky. Interface wiring is dense, so wrong controller IDs or IRQ indices could break only specific display outputs. The shared `sm8650_vbif` and common QoS tables must match Glymur's actual interconnect behavior. CWB, DSC, and merge resources require consistent topology for high-end pipelines.

## Test and Build Signals
Build signals are clean inclusion and correct resolution of all Glymur symbols. Runtime signals include successful Glymur DPU probe, enumeration of nine interfaces, allocation of DSPP-rich pipelines, DSC modes, CWB/writeback operation, no unexpected CTL or INTF IRQ failures, and bandwidth votes matching `glymur_perf_data`.
