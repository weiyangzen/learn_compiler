# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.c

## Purpose
`dpu_hw_catalog.c` provides shared DPU catalog constants, format lists, sub-block templates, QoS/VBIF/performance tables, CDM definitions, and includes for SoC-specific catalog fragments. It is the declarative hardware database used to instantiate DPU blocks and advertise capabilities.

## Important APIs/Data Structures
The file defines feature-mask macros for VIG, DMA, RGB, mixer, and WB blocks; DRM format arrays for plane and writeback support; rotation format configuration; shared `dpu_sspp_sub_blks`, `dpu_lm_sub_blks`, `dpu_dspp_sub_blks`, `dpu_pingpong_sub_blks`, `dpu_dsc_sub_blks`, `dpu_cdm_cfg`, `dpu_vbif_cfg`, and QoS LUT tables. It includes many `catalog/dpu_*` headers that define exported `dpu_mdss_cfg` instances.

## Control Flow
There is no runtime algorithm beyond static initialization. Preprocessor macros expand common sub-block definitions, reducing duplication across SoC catalog files. The included SoC headers consume these shared definitions to construct per-platform `dpu_mdss_cfg` objects.

## Dependencies
The file depends on DRM fourcc definitions through included DPU headers, interrupt index definitions, platform and OF headers, DPU KMS types, and the SoC catalog headers under `catalog/`. It also relies on feature-bit enums from `dpu_hw_catalog.h`.

## Integration Points
DPU KMS selects a platform catalog and passes entries to hardware init wrappers such as CTL, INTF, WB, CDM, CWB, DSPP, and DSC. Format lists are used by plane/writeback capability checks. VBIF and QoS data feed bandwidth, OT limit, QoS remap, and danger/safe LUT programming.

## Risks
Because this file is declarative, wrong base offsets, feature masks, format lists, or QoS values can cause hardware misprogramming without compiler errors. Shared templates must match each generation's register layout; a reused template with an incompatible block version can break scaling, CSC, dither, DSC, or DSPP features.

## Test/Build Signals
Build catches missing included catalog files and type mismatches. Runtime signals include successful probe for each SoC, correct block counts and base addresses, accepted formats matching hardware, no invalid IRQ indices, and display/writeback stability under bandwidth stress.
