# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c

## Purpose
This file provides DCN3 color-management helpers for programming gamma correction transfer regions and translating software transfer curves into DCN3 hardware PWL formats.

## Important APIs/Data Structures
Public functions are `cm_helper_program_gamcor_xfer_func()`, `cm3_helper_translate_curve_to_hw_format()`, `cm3_helper_convert_to_custom_float()`, and `is_rgb_equal()`. Important structures include `struct dcn3_xfer_func_reg`, `struct pwl_params`, `struct dc_transfer_func`, `struct pwl_result_data`, and `struct curve_points3`.

## Control Flow
Gamma correction programming writes start controls, linear slopes, end bases/slopes, and region offset/segment descriptors. Curve translation rejects null or bypass functions, chooses a 32-region distribution for PQ, gamma 2.2, and HLG or a compact low-range distribution otherwise, samples transfer-function points, accounts for DCN3's 257-point non-fixpoint behavior, computes corner points and deltas, optionally clamps shaper LUT fixed-point values, and converts to custom float. `is_rgb_equal()` scans register values for channel equality.

## Dependencies
The file depends on DCN30 DPP/color headers, `reg_helper`, `basics/conversion`, `custom_float`, DC fixed-point math, and transfer-function constants.

## Integration Points
DCN30 DPP/OPP color code can use these helpers to prepare and program gamma/shaper LUT data. The routines are DCN3-specific counterparts to DCN10 color helpers, with HLG support and changed point handling.

## Risks
The translation logic relies on buffer capacity for `hw_points + 1`. Fixed-point precision loss logs an error. Non-fixpoint conversion omits per-point delta conversion, matching DCN3 behavior but differing from DCN1 helpers. Out-of-range transfer-function indices return false.

## Test/Build Signals
Build requires DCN3 transfer register types and custom-float helpers. Runtime validation should cover PQ, HLG, gamma 2.2, sRGB-like low-region functions, shaper fixpoint mode, 257-point gamma correction mode, and RGB-equality optimization paths.
