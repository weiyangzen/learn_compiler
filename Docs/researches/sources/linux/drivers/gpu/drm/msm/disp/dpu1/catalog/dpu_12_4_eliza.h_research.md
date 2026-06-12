# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_4_eliza.h

## Purpose
`dpu_12_4_eliza.h` defines the Eliza DPU catalog for MDSS version 12.4. It is a compact variant in the MDSS 12 family, describing the available blocks, feature capabilities, interrupt lines, and lower bandwidth limits for the DPU driver.

## Important APIs and Data Structures
The exported object is `dpu_eliza_cfg`. It references `eliza_dpu_caps`, `eliza_mdp`, four CTLs, six SSPPs, four LMs, three DSPPs, eight pingpong blocks, four 3D merge blocks, three DSC entries, one WB block, four CWB blocks, four interfaces, `sm8650_vbif`, `dpu_cdm_5_x`, and `eliza_perf_data`.

## Control Flow
Runtime flow is driven by consumers of `dpu_eliza_cfg`; this header itself only provides static data. Probe code registers the block inventory, and atomic modeset resource assignment later uses the LM pairings, pingpong/merge links, DSC availability, and INTF controller mapping to form display pipelines.

## Dependencies
The file depends on common DPU catalog definitions, feature masks for VIG and DMA blocks, shared sub-block structures, DPU IRQ macros, QoS tables, writeback format lists, `dpu_cdm_5_x`, and `sm8650_vbif`.

## Integration Points
Eliza integrates modern DPU features such as source split, dim layer, idle power collapse, 3D merge, DSC, WB, and CWB while reducing resource counts from larger MDSS 12 catalogs. Four INTF entries connect the catalog to DSI/DP controller code, and perf data sets notably lower high/low bandwidth ceilings than SM8750 or Glymur.

## Risks
The reduced counts can expose allocation bugs if generic code assumes a larger MDSS 12 topology. Three DSC entries are unusual relative to symmetric larger catalogs, so DSC pairing and encoder allocation need attention. Perf `min_dram_ib = 1600000` and lower bandwidth limits must be correct to avoid underruns or over-voting.

## Test and Build Signals
Build validation should ensure `dpu_eliza_cfg` compiles with all shared symbols. Runtime signals include successful Eliza probe, modeset across all advertised interfaces, correct rejection when unavailable DSPP/DSC resources are requested, WB/CWB functionality, and stable underrun behavior under bandwidth-heavy compositions.
