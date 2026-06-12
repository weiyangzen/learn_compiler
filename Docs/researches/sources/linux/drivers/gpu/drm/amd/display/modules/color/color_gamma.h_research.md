# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/color_gamma.h

## Purpose
Declares the color gamma module interface and supporting data structures for regamma, HDR tone mapping, and calculation scratch buffers.

## Important APIs/data structures
Defines ADL-compatible `regamma_flags`, `regamma_ramp`, `regamma_coeff`, `regamma_lut`, `hdr_tm_params`, `calculate_buffer`, and `translate_from_linear_space_args`. Declares setup/precompute helpers and the two main public APIs: `mod_color_calculate_regamma_params` and `mod_color_calculate_degamma_params`.

## Control flow
The header itself has no executable flow. Callers are expected to initialize X points once, then request degamma/regamma calculations with a destination `dc_transfer_func`, optional user ramp, capability flags, HDR tone-map parameters, and scratch buffer.

## Dependencies
Includes `color_table.h`, which provides table sizing and `fixed31_32` visibility through DC color types. Forward declarations avoid pulling in full DC color structures.

## Integration points
Used by DC color management code and implemented by `color_gamma.c`. `hdr_tm_params` is the interface between FreeSync HDR metadata and gamma curve generation.

## Risks
The scratch `calculate_buffer` is caller-provided and must be valid for regamma calculations. Several structures mirror external/ADL escape formats; bitfield or packing expectations must remain compatible with callers.

## Test/build signals
Build signals ensure prototypes match `color_gamma.c`. Runtime signals come from successful curve calculation for all supported predefined transfer functions and from correct behavior when optional ramps or HDR parameters are absent.
