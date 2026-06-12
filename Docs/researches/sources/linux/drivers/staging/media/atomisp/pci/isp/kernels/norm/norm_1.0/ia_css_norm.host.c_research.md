# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/norm/norm_1.0/ia_css_norm.host.c

## Purpose
This host implementation belongs to the `norm/norm_1.0` atomisp ISP kernel area and documents the host-side contract for normalization/kernel support.

## Important APIs and Data Structures
- No local functions, structs, enums, or non-guard macros are defined; the file is an include/contract placeholder for the kernel family.

## Control Flow
- No executable control flow is present in the file.

## Dependencies
- Direct includes: `ia_css_norm.host.h`.
- Includes that are also in this work item by basename: `ia_css_norm.host.h`.

## Integration Points
- Integrated by the atomisp host pipeline when preparing ISP binary parameters and when tracing kernel configuration.
- Same-directory companions in this work item: `ia_css_norm.host.h`, `ia_css_norm_param.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 8 lines; generated report is based only on this listed file and its literal include/declaration text.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
