# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.h

## Purpose
This header declares the iSHARP filter and LUT helper interface used by SSPL scaler programming.

## Important APIs/Data Structures
- `NUM_SHARPNESS_ADJ_LEVELS` defines the number of scale-ratio adjustment thresholds.
- `struct scale_ratio_to_sharpness_level_adj` maps a ratio fraction to a sharpness-level decrement.
- `struct isharp_1D_lut_pregen` stores a generated 1D LUT and its sharpness key.
- `enum system_setup` distinguishes `SDR_NL`, `SDR_L`, `HDR_NL`, `HDR_L`, and `NUM_SHARPNESS_SETUPS`.
- Public helper declarations cover blur/scale data programming, iSHARP 1D LUT generation and retrieval, and S1.12/S1.10 coefficient lookup.

## Control Flow
The header has no executable flow. It defines the shared enum/structures and declares the namespaced helper functions implemented in `dc_spl_isharp_filters.c`.

## Dependencies
It includes `dc_spl_types.h`, which supplies `struct dscl_prog_data`, `struct spl_scaler_data`, `struct spl_fixed31_32`, `struct adaptive_sharpness`, `enum scale_to_sharpness_policy`, `ISHARP_LUT_TABLE_SIZE`, and the namespace macro.

## Integration Points
`dc_spl.c` includes this header to build and copy iSHARP LUTs and to attach blur/scale coefficient tables to `dscl_prog_data`. Other SSPL code can call the public coefficient getters for valid tap counts.

## Risks
The enum values index the static generated-LUT cache in the implementation; reordering them can invalidate assumptions. Struct layout changes must match implementation code and any consumers. Public getters rely on callers passing supported tap counts.

## Test/Build Signals
Successful compilation of `dc_spl.c` and `dc_spl_isharp_filters.c` confirms declaration consistency. Runtime validation should verify each `system_setup` index is valid and each supported tap count returns the intended table type.
