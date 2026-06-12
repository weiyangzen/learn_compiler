# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/yuv444_io_ls/ia_css_yuv444_io.host.h

## Purpose
This host interface header belongs to the `ipu2_io_ls/yuv444_io_ls` atomisp ISP kernel area and documents the host-side contract for IPU2 line-store I/O. It declares `ia_css_yuv444_io_config`. The in-file comments identify this surface as: __YUV44_IO_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_yuv444_io_config`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_yuv444_io_param.h`, `ia_css_yuv444_io_types.h`, `ia_css_binary.h`, `sh_css_internal.h`.
- Includes that are also in this work item by basename: `ia_css_yuv444_io_param.h`, `ia_css_yuv444_io_types.h`.
- Other included contracts referenced by name: `ia_css_binary.h`, `sh_css_internal.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_yuv444_io.host.c`, `ia_css_yuv444_io_param.h`, `ia_css_yuv444_io_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 20 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
