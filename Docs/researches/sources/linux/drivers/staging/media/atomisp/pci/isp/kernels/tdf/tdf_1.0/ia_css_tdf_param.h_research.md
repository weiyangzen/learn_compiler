# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_param.h

## Purpose
This ISP parameter layout header belongs to the `tdf/tdf_1.0` atomisp ISP kernel area and documents the host-side contract for temporal denoise filtering. Its main payload is `struct ia_css_isp_tdf_vmem_params` plus 1 other struct(s). The in-file comments identify this surface as: needed for VMEM_ARRAY

## Important APIs and Data Structures
- `struct ia_css_isp_tdf_vmem_params` fields: `pyramid`, `threshold_flat`, `threshold_detail`.
- `struct ia_css_isp_tdf_dmem_params` fields: `Epsilon_0`, `Epsilon_1`, `EpsScaleText`, `EpsScaleEdge`, `Sepa_flat`, `Sepa_Edge`, `Blend_Flat`, `Blend_Text`, `Blend_Edge`, `Shading_Gain`, `Shading_baseGain`, `LocalY_Gain`, `LocalY_baseGain`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `vmem.h`.
- Other included contracts referenced by name: `type_support.h`, `vmem.h`.
- Notable compile-time symbols referenced: `ISP_VEC_NELEMS`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_tdf.host.c`, `ia_css_tdf.host.h`, `ia_css_tdf_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 36 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
