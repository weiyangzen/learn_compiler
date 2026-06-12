# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_types.h

## Purpose
This CSS/API type header belongs to the `dp/dp_1.0` atomisp ISP kernel area and documents the host-side contract for defect-pixel correction. Its main payload is `struct ia_css_dp_config`. The in-file comments identify this surface as: @file CSS-API header file for Defect Pixel Correction (DPC) parameters.

## Important APIs and Data Structures
- `struct ia_css_dp_config` fields: `threshold`, `gain`, `gr`, `r`, `b`, `gb`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_dp.host.c`, `ia_css_dp.host.h`, `ia_css_dp_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 41 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
