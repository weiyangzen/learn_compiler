# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.h

## Purpose
`dpu_hw_dspp.h` declares the DSPP hardware abstraction for display post-processing color features, specifically pixel color correction and gamma correction.

## Important APIs/Data Structures
`struct dpu_hw_pcc_coeff` and `struct dpu_hw_pcc_cfg` hold RGB correction coefficients. `struct dpu_hw_gc_lut` contains gamma LUT flags and three component arrays of `PGC_TBL_LEN` entries. `struct dpu_hw_dspp_ops` exposes `setup_pcc()` and `setup_gc()`. `struct dpu_hw_dspp` stores the register map, DSPP id, catalog caps, and ops. Constants include `DPU_GAMMA_LUT_SIZE`, `PGC_TBL_LEN`, and `PGC_8B_ROUND`.

## Control Flow
The header only declares types and the `to_dpu_hw_dspp()` helper. Runtime behavior is implemented in `dpu_hw_dspp.c` after `dpu_hw_dspp_init()`.

## Dependencies
It depends on DPU catalog `struct dpu_dspp_cfg`, common hardware block types, and kernel integer types. Consumers need CTL flush support to latch programmed DSPP sub-blocks.

## Integration Points
DSPP objects are created from catalog DSPP entries and used by display color-management paths. CTL DSPP flush ops integrate with this wrapper to apply PCC and GC updates.

## Risks
Large LUT payloads are passed by pointer without size metadata beyond fixed constants; callers must provide valid storage. Optional ops depend on catalog sub-block presence, so users need NULL checks.

## Test/Build Signals
Compilation checks users against the PCC/GC structures and init signature. Runtime validation includes successful PCC/gamma updates and no NULL-op calls on DSPP instances lacking a sub-block.
