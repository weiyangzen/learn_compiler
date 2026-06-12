# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc_types.h

## Purpose
This CSS/API type header belongs to the `csc/csc_1.0` atomisp ISP kernel area and documents the host-side contract for color-space conversion/color correction. Its main payload is `struct ia_css_cc_config`. The in-file comments identify this surface as: @file CSS-API header file for Color Space Conversion parameters.

## Important APIs and Data Structures
- `struct ia_css_cc_config` fields: `fraction_bits`, `matrix`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_csc.host.c`, `ia_css_csc.host.h`, `ia_css_csc_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 71 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
