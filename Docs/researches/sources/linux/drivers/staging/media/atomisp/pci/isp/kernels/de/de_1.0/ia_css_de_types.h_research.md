# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_types.h

## Purpose
This CSS/API type header belongs to the `de/de_1.0` atomisp ISP kernel area and documents the host-side contract for demosaic enhancement. Its main payload is `struct ia_css_de_config`. The in-file comments identify this surface as: @file CSS-API header file for Demosaic (bayer-to-YCgCo) parameters.

## Important APIs and Data Structures
- `struct ia_css_de_config` fields: `pixelnoise`, `c1_coring_threshold`, `c2_coring_threshold`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_de.host.c`, `ia_css_de.host.h`, `ia_css_de_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 35 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
