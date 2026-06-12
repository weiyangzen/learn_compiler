# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_types.h

## Purpose
This CSS/API type header belongs to the `output/output_1.0` atomisp ISP kernel area and documents the host-side contract for output frame formatting. Its main payload is `struct ia_css_output_configuration` plus 3 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for parameters of output frames.

## Important APIs and Data Structures
- `struct ia_css_output_configuration` fields: `info`.
- `struct ia_css_output0_configuration` fields: `info`.
- `struct ia_css_output1_configuration` fields: `info`.
- `struct ia_css_output_config` fields: `enable_hflip`, `enable_vflip`.
- File-scope data: `ia_css_frame_info`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_output.host.c`, `ia_css_output.host.h`, `ia_css_output_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 40 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
