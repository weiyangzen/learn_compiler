# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_param.h

## Purpose
This ISP parameter layout header belongs to the `sc/sc_1.0` atomisp ISP kernel area and documents the host-side contract for shading correction. Its main payload is `struct sh_css_isp_sc_params` plus 1 other struct(s). The in-file comments identify this surface as: SC (Shading Corrction)

## Important APIs and Data Structures
- `struct sh_css_isp_sc_params` fields: `gain_shift`.
- `struct sh_css_isp_sc_isp_config` fields: `interped_gain_hor_slice_bqs`, `internal_frame_origin_y_bqs_on_sctbl`.
- Macros/constants: `SH_CSS_SC_INTERPED_GAIN_HOR_SLICE_TIMES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.
- Notable compile-time symbols referenced: `ISP_SLICE_NELEMS`, `SH_CSS_SC_INTERPED_GAIN_HOR_SLICE_TIMES`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_sc.host.c`, `ia_css_sc.host.h`, `ia_css_sc_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 35 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
