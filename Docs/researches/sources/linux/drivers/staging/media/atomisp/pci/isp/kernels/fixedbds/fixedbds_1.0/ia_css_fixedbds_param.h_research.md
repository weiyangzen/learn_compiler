# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/fixedbds/fixedbds_1.0/ia_css_fixedbds_param.h

## Purpose
This ISP parameter layout header belongs to the `fixedbds/fixedbds_1.0` atomisp ISP kernel area and documents the host-side contract for fixed Bayer downscaling. Its main payload is `struct sh_css_isp_bds_params`. The in-file comments identify this surface as: ISP2401

## Important APIs and Data Structures
- `struct sh_css_isp_bds_params` fields: `baf_strength`.
- Macros/constants: `BDS_UNIT`, `FRAC_LOG`, `FRAC_ACC`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_fixedbds_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 25 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
