# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common_types.h

## Purpose
This CSS/API type header belongs to the `sdis/common` atomisp ISP kernel area and documents the host-side contract for digital video stabilization/statistics. Its main payload is `struct ia_css_dvs_grid_dim` plus 10 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for DVS statistics parameters.

## Important APIs and Data Structures
- `struct ia_css_dvs_grid_dim` fields: `width`, `height`.
- `struct ia_css_sdis_info` fields: `dim`, `pad`, `grid`, `coef`, `proj`, `deci_factor_log2`.
- `struct ia_css_dvs_grid_res` fields: `width`, `aligned_width`, `height`, `aligned_height`.
- `struct ia_css_dvs_grid_info` fields: `enable`, `width`, `aligned_width`, `height`, `aligned_height`, `bqs_per_grid_cell`, `num_hor_coefs`, `num_ver_coefs`.
- `struct dvs_stat_public_dvs_global_cfg` fields: `kappa`, `match_shift`, `ybin_mode`.
- `struct dvs_stat_public_dvs_level_grid_cfg` fields: `grid_width`, `grid_height`, `block_width`, `block_height`.
- `struct dvs_stat_public_dvs_level_grid_start` fields: `x_start`, `y_start`, `enable`.
- `struct dvs_stat_public_dvs_level_grid_end` fields: `x_end`, `y_end`.
- Macros/constants: `IA_CSS_DVS_STAT_NUM_OF_LEVELS`, `DEFAULT_DVS_GRID_INFO`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.
- Notable compile-time symbols referenced: `IA_CSS_DVS_STAT_NUM_OF_LEVELS`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_sdis_common.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 212 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
