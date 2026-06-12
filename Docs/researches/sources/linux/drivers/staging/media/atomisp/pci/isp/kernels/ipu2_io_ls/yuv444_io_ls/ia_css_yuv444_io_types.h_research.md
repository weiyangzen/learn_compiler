# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/yuv444_io_ls/ia_css_yuv444_io_types.h

## Purpose
This CSS/API type header belongs to the `ipu2_io_ls/yuv444_io_ls` atomisp ISP kernel area and documents the host-side contract for IPU2 line-store I/O. It primarily defines compile-time constants such as `__IA_CSS_YUV444_IO_TYPES`.

## Important APIs and Data Structures
- Macros/constants: `__IA_CSS_YUV444_IO_TYPES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `../common/ia_css_common_io_types.h`.
- Other included contracts referenced by name: `../common/ia_css_common_io_types.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_yuv444_io.host.c`, `ia_css_yuv444_io.host.h`, `ia_css_yuv444_io_param.h`.

## Risks
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 14 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
