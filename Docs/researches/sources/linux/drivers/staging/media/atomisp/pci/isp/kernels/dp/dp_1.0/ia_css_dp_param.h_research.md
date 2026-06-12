# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_param.h

## Purpose
This ISP parameter layout header belongs to the `dp/dp_1.0` atomisp ISP kernel area and documents the host-side contract for defect-pixel correction. Its main payload is `struct sh_css_isp_dp_params`. The in-file comments identify this surface as: DP (Defect Pixel Correction)

## Important APIs and Data Structures
- `struct sh_css_isp_dp_params` fields: `threshold_single`, `threshold_2adjacent`, `gain`, `coef_rr_gr`, `coef_rr_gb`, `coef_bb_gb`, `coef_bb_gr`, `coef_gr_rr`, `coef_gr_bb`, `coef_gb_bb`, `coef_gb_rr`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `bnr/bnr_1.0/ia_css_bnr_param.h`.
- Other included contracts referenced by name: `type_support.h`, `bnr/bnr_1.0/ia_css_bnr_param.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_dp.host.c`, `ia_css_dp.host.h`, `ia_css_dp_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 29 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
