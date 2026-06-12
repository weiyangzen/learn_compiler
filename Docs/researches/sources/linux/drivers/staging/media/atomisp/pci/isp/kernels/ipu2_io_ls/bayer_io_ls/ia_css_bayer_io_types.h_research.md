# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/bayer_io_ls/ia_css_bayer_io_types.h

## Purpose
This CSS/API type header belongs to the `ipu2_io_ls/bayer_io_ls` atomisp ISP kernel area and documents the host-side contract for IPU2 line-store I/O. The in-file comments identify this surface as: __IA_CSS_BAYER_IO_TYPES_H

## Important APIs and Data Structures
- No local functions, structs, enums, or non-guard macros are defined; the file is an include/contract placeholder for the kernel family.

## Control Flow
- No executable control flow is present in the file.

## Dependencies
- Direct includes: `../common/ia_css_common_io_types.h`.
- Other included contracts referenced by name: `../common/ia_css_common_io_types.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_bayer_io.host.c`, `ia_css_bayer_io.host.h`, `ia_css_bayer_io_param.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 13 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
