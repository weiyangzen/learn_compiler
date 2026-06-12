# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr_param.h

## Purpose
This ISP parameter layout header belongs to the `cnr/cnr_1.0` atomisp ISP kernel area and documents the host-side contract for chroma noise reduction. The in-file comments identify this surface as: CNR (Chroma Noise Reduction)

## Important APIs and Data Structures
- No local functions, structs, enums, or non-guard macros are defined; the file is an include/contract placeholder for the kernel family.

## Control Flow
- No executable control flow is present in the file.

## Dependencies
- Direct includes: `type_support.h`, `../../ynr/ynr_1.0/ia_css_ynr_param.h`.
- Other included contracts referenced by name: `type_support.h`, `../../ynr/ynr_1.0/ia_css_ynr_param.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_cnr.host.c`, `ia_css_cnr.host.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 17 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
