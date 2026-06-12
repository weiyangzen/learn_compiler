# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/color_gamma.c

## Purpose
Implements generation and mapping of degamma/regamma transfer curves for AMD display hardware. It builds distributed hardware points for predefined transfer functions, PQ/de-PQ, HLG, FreeSync HDR tone mapping, and user-provided gamma/LUT ramps.

## Important APIs/data structures
Public functions are `setup_x_points_distribution`, `log_x_points_distribution`, `precompute_pq`, `precompute_de_pq`, `mod_color_calculate_degamma_params`, and `mod_color_calculate_regamma_params`. Internal structures include `coordinates_x`, `dividers`, `gamma_coefficients`, `pwl_float_data`, `pwl_float_data_ex`, `gamma_pixel`, and `pixel_gamma_point` from DC color types. The file contains a large hardcoded PQ numerator table for SDR white level 80.

## Control flow
Setup first builds exponential X-point distribution over `MAX_HW_POINTS`. PQ/de-PQ paths use cached tables where possible. Predefined gamma paths build coefficients and translate between linear/non-linear spaces with fixed-point math. Custom ramps are scaled, mapped from hardware points to user ramp positions, interpolated, clamped, and optionally composed with 1D LUT data. Public degamma/regamma functions allocate scratch arrays, select the transfer function path, fill `tf_pts`, and free scratch memory.

## Dependencies
Includes `dc.h`, `opp.h`, and `color_gamma.h`. Relies heavily on `fixed31_32` math, `color_table.c` storage, kernel allocation helpers, DC transfer-function types, and logging macros.

## Integration points
Called by color management and stream/plane programming paths that need `dc_transfer_func_distributed_points` for hardware. FreeSync HDR code passes `hdr_tm_params`; user color APIs pass `dc_gamma` ramps.

## Risks
Fixed-point transcendental functions have range limits, so very small or large inputs are handled with skips/clamps in several paths. Allocation failure returns false. Cached PQ tables are valid only for assumptions documented in comments. Custom ramp mapping depends on ramp type and entry count consistency.

## Test/build signals
Build signals include successful linkage with color table and DC color types. Functional signals include correct SRGB/PQ/HLG curves, ROM bypass when allowed, no allocation leaks on failure paths, stable clipping behavior, and correct composition of GAMMA_RGB_256, GAMMA_RGB_FLOAT_1024, GAMMA_CS_TFM_1D, and GAMMA_CUSTOM ramps.
