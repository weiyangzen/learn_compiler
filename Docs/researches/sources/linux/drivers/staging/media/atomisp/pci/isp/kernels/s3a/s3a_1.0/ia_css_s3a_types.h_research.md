# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_types.h

## Purpose
This CSS/API type header belongs to the `s3a/s3a_1.0` atomisp ISP kernel area and documents the host-side contract for 3A statistics collection. Its main payload is `struct ia_css_3a_grid_info` plus 4 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for 3A statistics parameters.

## Important APIs and Data Structures
- `struct ia_css_3a_grid_info` fields: `ae_grd_info`, `awb_enable`, `awb_grd_info`, `af_enable`, `af_grd_info`, `awb_fr_enable`, `awb_fr_grd_info`, `elem_bit_depth`, `use_dmem`, `has_histogram`, `width`, `height`, `aligned_width`, `aligned_height`, `bqs_per_grid_cell`, `deci_factor_log2`.
- `struct ia_css_3a_config` fields: `ae_y_coef_r`, `ae_y_coef_g`, `ae_y_coef_b`, `awb_lg_high_raw`, `awb_lg_low`, `awb_lg_high`, `af_fir1_coef`, `af_fir2_coef`.
- `struct ia_css_3a_output` fields: `ae_y`, `awb_cnt`, `awb_gr`, `awb_r`, `awb_b`, `awb_gb`, `af_hpf1`, `af_hpf2`.
- `struct ia_css_3a_statistics` fields: `grid`, `data`, `rgby_data`.
- `struct ia_css_3a_rgby_output` fields: `r`, `g`, `b`, `y`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `ia_css_frac.h`, `../../../../components/stats_3a/src/stats_3a_public.h`.
- Other included contracts referenced by name: `ia_css_frac.h`, `../../../../components/stats_3a/src/stats_3a_public.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_s3a.host.c`, `ia_css_s3a.host.h`, `ia_css_s3a_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 214 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
