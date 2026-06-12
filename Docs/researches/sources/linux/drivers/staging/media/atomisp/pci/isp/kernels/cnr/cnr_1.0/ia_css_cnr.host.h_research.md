# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_1.0/ia_css_cnr.host.h

## Purpose
This host interface header belongs to the `cnr/cnr_1.0` atomisp ISP kernel area and documents the host-side contract for chroma noise reduction. It declares `ia_css_init_cnr_state`. The in-file comments identify this surface as: struct sh_css_isp_cnr_vmem_state

## Important APIs and Data Structures
- Function declarations: `ia_css_init_cnr_state`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_cnr_param.h`.
- Includes that are also in this work item by basename: `ia_css_cnr_param.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_cnr.host.c`, `ia_css_cnr_param.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 18 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
