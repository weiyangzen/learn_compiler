# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_types.h

## Purpose
This CSS/API type header belongs to the `dpc2` atomisp ISP kernel area and documents the host-side contract for second-generation defect-pixel correction. Its main payload is `struct ia_css_dpc2_config`. The in-file comments identify this surface as: @file CSS-API header file for Defect Pixel Correction 2 (DPC2) parameters.

## Important APIs and Data Structures
- `struct ia_css_dpc2_config` fields: `metric1`, `metric2`, `metric3`, `wb_gain_gr`, `wb_gain_r`, `wb_gain_b`, `wb_gain_gb`.
- Macros/constants: `METRIC1_ONE_FP`, `METRIC2_ONE_FP`, `METRIC3_ONE_FP`, `WBGAIN_ONE_FP`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_dpc2.host.c`, `ia_css_dpc2.host.h`, `ia_css_dpc2_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 52 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
