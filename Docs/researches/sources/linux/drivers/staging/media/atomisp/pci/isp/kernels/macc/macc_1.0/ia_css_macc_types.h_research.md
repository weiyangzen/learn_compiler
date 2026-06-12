# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_types.h

## Purpose
This CSS/API type header belongs to the `macc/macc_1.0` atomisp ISP kernel area and documents the host-side contract for MACC color correction tables. Its main payload is `struct ia_css_macc_table`. The in-file comments identify this surface as: @file CSS-API header file for Multi-Axis Color Correction (MACC) parameters.

## Important APIs and Data Structures
- `struct ia_css_macc_table` fields: `data`.
- Macros/constants: `IA_CSS_MACC_NUM_AXES`, `IA_CSS_MACC_NUM_COEFS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.
- Notable compile-time symbols referenced: `IA_CSS_MACC_NUM_AXES`, `IA_CSS_MACC_NUM_COEFS`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_macc.host.c`, `ia_css_macc.host.h`, `ia_css_macc_param.h`, `ia_css_macc_table.host.c`, `ia_css_macc_table.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 56 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
