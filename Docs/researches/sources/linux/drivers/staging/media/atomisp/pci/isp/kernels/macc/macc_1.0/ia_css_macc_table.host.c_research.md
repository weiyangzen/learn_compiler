# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_table.host.c

## Purpose
This host implementation belongs to the `macc/macc_1.0` atomisp ISP kernel area and documents the host-side contract for MACC color correction tables. The in-file comments identify this surface as: Multi-Axes Color Correction table for ISP1. 64values = 2x2matrix for 16area, [s2.13] ineffective: 16 of "identity 2x2 matrix" {8192,0,0,8192}

## Important APIs and Data Structures
- File-scope data: `default_macc_table`, `default_macc2_table`.

## Control Flow
- No executable control flow is present in the file.

## Dependencies
- Direct includes: `system_global.h`, `ia_css_types.h`, `ia_css_macc_table.host.h`.
- Includes that are also in this work item by basename: `ia_css_macc_table.host.h`.
- Other included contracts referenced by name: `system_global.h`, `ia_css_types.h`.

## Integration Points
- Integrated by the atomisp host pipeline when preparing ISP binary parameters and when tracing kernel configuration.
- Same-directory companions in this work item: `ia_css_macc.host.c`, `ia_css_macc.host.h`, `ia_css_macc_param.h`, `ia_css_macc_table.host.h`, `ia_css_macc_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 44 lines; generated report is based only on this listed file and its literal include/declaration text.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
