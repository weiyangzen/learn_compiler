# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_types.h

## Purpose
This CSS/API type header belongs to the `macc/macc1_5` atomisp ISP kernel area and documents the host-side contract for MACC color correction tables. Its main payload is `struct ia_css_macc1_5_table` plus 1 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for Multi-Axis Color Conversion algorithm parameters.

## Important APIs and Data Structures
- `struct ia_css_macc1_5_table` fields: `data`.
- `struct ia_css_macc1_5_config` fields: `exp`.
- Macros/constants: `IA_CSS_MACC_NUM_AXES`, `IA_CSS_MACC_NUM_COEFS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.
- Notable compile-time symbols referenced: `IA_CSS_MACC_NUM_AXES`, `IA_CSS_MACC_NUM_COEFS`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_macc1_5.host.c`, `ia_css_macc1_5.host.h`, `ia_css_macc1_5_param.h`, `ia_css_macc1_5_table.host.c`, `ia_css_macc1_5_table.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 66 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
