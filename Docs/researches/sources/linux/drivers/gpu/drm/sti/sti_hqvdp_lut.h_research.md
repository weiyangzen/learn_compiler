# Research: sources/linux/drivers/gpu/drm/sti/sti_hqvdp_lut.h

## Purpose
`sti_hqvdp_lut.h` stores scaler coefficient lookup tables used by HQVDP horizontal/vertical source resampling.

## Important APIs/Data Structures
The header defines `NB_COEF`, shift constants for LUT A through F, and static `u32` coefficient arrays including `coef_lut_a_legacy`, `coef_lut_b`, and legacy Y/C variants for LUT C, D, E, and F. Each table has 128 coefficients.

## Control Flow
The header has no executable flow, but its tables are selected by `sti_hqvdp_update_hvsrc()` in `sti_hqvdp.c` according to the computed scale factor. The chosen luma/chroma tables and shifts are copied into HQVDP firmware command structures.

## Dependencies
It relies on `u32` being available in includers. It is included only by the HQVDP implementation in this work set.

## Integration Points
`sti_hqvdp.c` compares table prefixes in debugfs to identify active LUTs, and copies complete tables into `struct sti_hqvdp_hvsrc` command fields for Y and C horizontal/vertical coefficients.

## Risks
The tables are static register-level data with no runtime validation. A coefficient typo or wrong threshold in the HQVDP selector would produce image-quality or scaling artifacts rather than a compile-time failure. The header contributes significant object data to any file that includes it.

## Test/Build Signals
Build signals are successful inclusion with `u32` defined. Runtime signals are HQVDP debugfs reporting expected LUT names for scale factors and visually correct scaling across downscale, 1:1, and upscale cases.
