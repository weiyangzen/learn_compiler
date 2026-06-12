# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_state.h

## Purpose
This state layout header belongs to the `ref/ref_1.0` atomisp ISP kernel area and documents the host-side contract for reference-frame buffering. Its main payload is `struct sh_css_isp_ref_dmem_state`. The in-file comments identify this surface as: REF (temporal noise reduction)

## Important APIs and Data Structures
- `struct sh_css_isp_ref_dmem_state` fields: `ref_in_buf_idx`, `ref_out_buf_idx`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as a shared kernel-family contract under the listed atomisp ISP source subset.
- Same-directory companions in this work item: `ia_css_ref.host.c`, `ia_css_ref.host.h`, `ia_css_ref_param.h`, `ia_css_ref_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 19 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
