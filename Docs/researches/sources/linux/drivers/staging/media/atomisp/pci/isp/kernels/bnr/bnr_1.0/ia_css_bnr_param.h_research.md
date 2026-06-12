# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr_param.h

## Purpose
This ISP parameter layout header belongs to the `bnr/bnr_1.0` atomisp ISP kernel area and documents the host-side contract for Bayer noise reduction. Its main payload is `struct sh_css_isp_bnr_params`. The in-file comments identify this surface as: BNR (Bayer Noise Reduction)

## Important APIs and Data Structures
- `struct sh_css_isp_bnr_params` fields: `gain_all`, `gain_dir`, `threshold_low`, `threshold_width_log2`, `threshold_width`, `clip`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_bnr.host.c`, `ia_css_bnr.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 23 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
