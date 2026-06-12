# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.c

## Purpose
This file implements the DCN1.0 Display Pipe Processor base behavior: state readout, scaler tap selection, reset, regamma programming, format/converter setup, cursor programming, DPP clock control, cursor force-disable, and constructor setup.

## Important APIs and data structures
- `dpp_read_state()` reads DPP color/gamut state from registers into `struct dcn_dpp_state`.
- `dpp1_get_optimal_number_of_taps()` chooses scaler taps and validates FP16/downscale constraints.
- `dpp_reset()` clears cached filter, scaler, PWL, cursor position, and attribute state.
- `dpp1_cnv_setup()` programs format conversion, alpha enablement, degamma float mode, input CSC, and cursor disablement for formats that require it.
- Cursor APIs include `dpp1_set_cursor_attributes()`, `dpp1_set_cursor_position()`, `dpp1_cnv_set_optional_cursor_attributes()`, and `dpp_force_disable_cursor()`.
- `dpp1_dppclk_control()` gates/enables DPP clock fields.
- `dpp1_construct()` initializes `struct dcn10_dpp`, function pointers, caps, register tables, and line-buffer metadata.

## Control flow
Scaler tap selection rejects unsupported FP16 scaling and debug-limited downscale widths, normalizes exact 4.0 ratios, applies default taps, forces legal chroma tap counts, and collapses identity ratios to one tap unless forced scaling is enabled.

Format setup first classifies fixed/fixed16/float formats, programs converter bypass/expansion/output FP, then maps surface pixel formats to hardware pixel-format codes, default color spaces, input CSC selection, alpha enablement, and cursor disable requirements. Cursor position programming transforms hotspot and source offsets for 90/180/270-degree rotations, clips against viewport bounds, and updates hardware only when enable state changes and cursor offload is not active.

## Dependencies
The file includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn10/dcn10_dpp.h`, and `basics/conversion.h`. It depends on DPP color-management and scaler helpers declared in the DCN10 DPP headers, register macros, fixed-point helpers, and DC debug options.

## Integration points
The constructor installs `dcn10_dpp_funcs` into the generic `struct dpp` interface used by resource pools and DC pipe programming. The DPP Makefile includes this object through the DCN10 object group, and later DCN generations inherit or extend similar behavior.

## Risks
- Hardware register programming relies on correct register/shift/mask tables for each instance.
- Cursor rotation and clipping logic is sensitive to viewport and hotspot math.
- Format-to-color-space defaults can affect CSC programming and cursor availability for YUV formats.
- The function table has several NULL advanced color entries, reflecting unsupported 3D LUT/shaper/blend programming in this generation.

## Test/build signals
Build success validates register macro and function-table compatibility. Runtime signals include correct DPP construction, successful scaler setup for identity and scaled modes, expected pixel-format programming, stable cursor behavior under rotation/clipping, and correct DPP clock gating.
