# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2_types.h

## Purpose
This CSS/API type header belongs to the `bnr/bnr2_2` atomisp ISP kernel area and documents the host-side contract for Bayer noise reduction. Its main payload is `struct ia_css_bnr2_2_config`. The in-file comments identify this surface as: @file CSS-API header file for Bayer Noise Reduction parameters.

## Important APIs and Data Structures
- `struct ia_css_bnr2_2_config` fields: `d_var_gain_r`, `d_var_gain_g`, `d_var_gain_b`, `d_var_gain_slope_r`, `d_var_gain_slope_g`, `d_var_gain_slope_b`, `n_var_gain_r`, `n_var_gain_g`, `n_var_gain_b`, `n_var_gain_slope_r`, `n_var_gain_slope_g`, `n_var_gain_slope_b`, `dir_thres`, `dir_thres_w`, `var_offset_coef`, `dir_gain`, `detail_gain`, `detail_gain_divisor`, and 5 more.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_bnr2_2.host.h`, `ia_css_bnr2_2_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 64 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
