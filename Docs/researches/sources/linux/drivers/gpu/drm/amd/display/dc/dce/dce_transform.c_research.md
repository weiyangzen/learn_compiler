# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_transform.c

## Purpose
- Implements the DCE transform block backend for scaler programming, line-buffer depth, gamut remap, output CSC, bit-depth reduction, denormalization, dithering, and regamma LUT programming.
- Provides DCE and optional DCE6-specific `transform_funcs` tables used by the DC pipeline to configure pre-output pixel processing.

## Important APIs/Data Structures
- `dce_transform_funcs` maps the generic `struct transform_funcs` contract to DCE implementations for reset, scaler setup, gamut remap, CSC, regamma, pixel storage depth, and tap selection.
- `struct scaler_data`, `struct scaling_taps`, and `struct scl_ratios_inits` drive scaler bypass, tap count, ratio, viewport, overscan, and coefficient programming.
- `global_color_matrix[]` supplies predefined output CSC matrices for sRGB and YCbCr color spaces.
- `struct bit_depth_reduction_params`, `enum lb_pixel_depth`, color-depth enums, and local dither/round/truncate enums control output precision handling.
- `struct pwl_params`, gamma curve metadata, and `struct pwl_result_data` are written into REGAMMA region and LUT registers.

## Control Flow
- `dce_transform_construct()` initializes the base transform, function table, register metadata, supported line-buffer depths, and line-buffer sizing constants.
- Scaler programming in `dce_transform_set_scaler()` programs line-buffer memory, overscan, tap configuration, ratio/init registers, coefficient RAM when filters change, viewport, coefficient update completion, and alpha enablement.
- `dce_transform_get_optimal_number_of_taps()` determines taps from identity scaling, caller-provided taps, default 4-tap policy, chroma rules, and line-buffer capacity.
- Pixel storage depth programming maps requested line-buffer depth to color depth, applies denormalization, chooses dither/round/truncate behavior, then writes line-buffer pixel-depth/expansion fields.
- Gamut remap and CSC paths convert fixed-point matrices or use predefined matrix tables, write matrix registers, and select hardware/software CSC modes.
- Regamma programming powers LUT memory, writes region/segment metadata, streams RGB and delta data into LUT data registers, and restores low-power memory state.

## Dependencies
- Depends on `dce_transform.h`, `reg_helper.h`, `opp.h`, `basics/conversion.h`, and `dc.h`.
- Uses fixed-point helpers, scaler filter providers such as `get_filter_4tap_16p()`, and register helper macros.
- Optional `CONFIG_DRM_AMD_DC_SI` blocks provide DCE6 alternate register sequences for scaler enablement and pixel-depth handling.

## Integration Points
- Implements the transform stage consumed by DC pipe resource programming before output pixel processing and OPP interaction.
- Shares CSC and regamma functions with OPP-style callbacks even though they are stored in the transform object.
- Uses debug visual-confirm settings to adjust overscan and visual behavior.
- Hardware register tables supplied through `dce_transform.h` allow the same logic to target DCE80, DCE100, DCE110, and DCE6 variants.

## Risks
- Scaler coefficient programming is stateful; stale `filter_h`/`filter_v` cache values or missed `SCL_COEF_UPDATE_COMPLETE` can leave hardware using old filters.
- Tap selection must respect line-buffer capacity; off-by-one errors can underflow taps or exceed supported lines.
- Bit-depth reduction and denormalization are tightly coupled to output color depth; wrong mapping causes banding, clipping, or incorrect range.
- Regamma LUT programming continues after a power-on timeout warning, which may hide hardware power-state failures until visual output is inspected.
- DCE6 conditional paths have different register semantics and are easy to regress when common code changes.

## Test/Build Signals
- Build success validates the transform function table and register helper calls for selected ASIC configurations.
- Runtime signals include correct scaling quality, no viewport/overscan artifacts, correct limited/full range output, valid gamma behavior, and no LUT power timeout warnings.
- Useful tests cover identity scaling, up/down scaling, chroma formats, all supported line-buffer depths, dither/round/truncate modes, gamut remap, CSC defaults, and regamma PWL updates.
