# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.c

## Purpose
This file provides DCN1 color-management helper routines for programming color matrices and transfer-function LUT metadata, and for translating fixed-point transfer curves into hardware PWL formats.

## Important APIs/Data Structures
Public helpers include `cm_helper_program_color_matrices()`, `cm_helper_read_color_matrices()`, `cm_helper_program_xfer_func()`, `cm_helper_convert_to_custom_float()`, `cm_helper_translate_curve_to_hw_format()`, and `cm_helper_translate_curve_to_degamma_hw_format()`. Core data structures are `struct color_matrices_reg`, `struct xfer_func_reg`, `struct pwl_params`, `struct dc_transfer_func`, `struct pwl_result_data`, and `struct curve_points3`.

## Control Flow
Matrix helpers iterate consecutive CSC registers and program or read two coefficients per register. Transfer-function programming writes start/end control registers and then region descriptors two regions at a time. Curve translation rejects null or bypass transfer functions, clears `pwl_params`, chooses region distribution based on PQ/GAMMA22 versus other functions, samples software transfer points into hardware points, computes start/end corner points and deltas, optionally clamps fixed-point shaper data, and converts values to custom float register encodings. Degamma translation is similar but fixed to 12 low regions.

## Dependencies
The implementation depends on `reg_helper` macros, `custom_float`, DC fixed-point math, `TRANSFER_FUNC_POINTS`, and DCN10 DPP/color structures.

## Integration Points
DPP and OPP color paths can use these helpers to convert DRM/DC transfer functions into register-ready LUT regions and CSC registers. Debug and state readback can reuse matrix reading.

## Risks
Indexing relies on `TRANSFER_FUNC_POINTS` and hardware point counts matching buffer sizes. PQ special handling assumes an end value of 125. Fixed-point clamping can lose delta precision; the code logs warnings in that path.

## Test/Build Signals
Build requires custom float and fixed-point helpers. Runtime signals include successful LUT programming for sRGB, PQ, gamma 2.2, degamma, and bypass rejection, plus no out-of-bounds log messages during transfer function translation.
