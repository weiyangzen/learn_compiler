# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_types.h

## Purpose
This CSS/API type header belongs to the `cnr/cnr_2` atomisp ISP kernel area and documents the host-side contract for chroma noise reduction. Its main payload is `struct ia_css_cnr_config`. The in-file comments identify this surface as: @file CSS-API header file for Chroma Noise Reduction (CNR) parameters

## Important APIs and Data Structures
- `struct ia_css_cnr_config` fields: `coring_u`, `coring_v`, `sense_gain_vy`, `sense_gain_vu`, `sense_gain_vv`, `sense_gain_hy`, `sense_gain_hu`, `sense_gain_hv`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_cnr2.host.c`, `ia_css_cnr2.host.h`, `ia_css_cnr2_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 47 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
