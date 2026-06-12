# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_types.h

## Purpose
This CSS/API type header belongs to the `sc/sc_1.0` atomisp ISP kernel area and documents the host-side contract for shading correction. Its main payload is `struct ia_css_shading_table` plus 1 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for Lens Shading Correction (SC) parameters.

## Important APIs and Data Structures
- `struct ia_css_shading_table` fields: `enable`, `sensor_width`, `sensor_height`, `width`, `height`, `fraction_bits`, `data`.
- `struct ia_css_shading_settings` fields: `enable_shading_table_conversion`.
- Enum declarations: `ia_css_sc_color`.
- Macros/constants: `IA_CSS_SC_NUM_COLORS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.
- Notable compile-time symbols referenced: `IA_CSS_SC_NUM_COLORS`, `IA_CSS_SC_COLOR_GR`, `IA_CSS_SC_COLOR_R`, `IA_CSS_SC_COLOR_B`, `IA_CSS_SC_COLOR_GB`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_sc.host.c`, `ia_css_sc.host.h`, `ia_css_sc_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 113 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
