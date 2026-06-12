# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_types.h

## Purpose
This CSS/API type header belongs to the `ref/ref_1.0` atomisp ISP kernel area and documents the host-side contract for reference-frame buffering. The in-file comments identify this surface as: Reference frame ISP block: reference frame

## Important APIs and Data Structures
- No local functions, structs, enums, or non-guard macros are defined; the file is an include/contract placeholder for the kernel family.

## Control Flow
- No executable control flow is present in the file.

## Dependencies
- Direct includes: `ia_css_frame_public.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_ref.host.c`, `ia_css_ref.host.h`, `ia_css_ref_param.h`, `ia_css_ref_state.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 18 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
