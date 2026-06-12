# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2_types.h

## Purpose
This CSS/API type header belongs to the `sdis/sdis_2` atomisp ISP kernel area and documents the host-side contract for digital video stabilization/statistics. Its main payload is `struct ia_css_dvs2_coef_types` plus 3 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for DVS statistics parameters.

## Important APIs and Data Structures
- `struct ia_css_dvs2_coef_types` fields: `odd_real`, `odd_imag`, `even_real`, `even_imag`.
- `struct ia_css_dvs2_coefficients` fields: `grid`, `hor_coefs`, `ver_coefs`.
- `struct ia_css_dvs2_stat_types` fields: `odd_real`, `odd_imag`, `even_real`, `even_imag`.
- `struct ia_css_dvs2_statistics` fields: `grid`, `hor_prod`, `ver_prod`.
- Macros/constants: `IA_CSS_DVS2_NUM_COEF_TYPES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `isp/kernels/sdis/common/ia_css_sdis_common_types.h`.
- Other included contracts referenced by name: `isp/kernels/sdis/common/ia_css_sdis_common_types.h`.
- Notable compile-time symbols referenced: `IA_CSS_DVS2_NUM_COEF_TYPES`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_sdis2.host.c`, `ia_css_sdis2.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 68 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
