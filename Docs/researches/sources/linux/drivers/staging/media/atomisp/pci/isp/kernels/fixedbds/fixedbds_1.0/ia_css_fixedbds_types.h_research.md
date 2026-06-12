# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/fixedbds/fixedbds_1.0/ia_css_fixedbds_types.h

## Purpose
This CSS/API type header belongs to the `fixedbds/fixedbds_1.0` atomisp ISP kernel area and documents the host-side contract for fixed Bayer downscaling. Its main payload is `struct sh_css_bds_factor`. The in-file comments identify this surface as: __IA_CSS_FIXEDBDS_TYPES_H

## Important APIs and Data Structures
- `struct sh_css_bds_factor` fields: `numerator`, `denominator`, `bds_factor`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_fixedbds_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 17 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
