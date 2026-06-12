# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.c

## Purpose
Implements the DCE input pixel processor callbacks for cursor programming, prescale, legacy input LUT loading, and degamma control.

## Important APIs/data structures
- `dce_ipp_construct()` and SI-only `dce60_ipp_construct()` initialize `struct dce_ipp` and install an `ipp_funcs` table.
- `dce_ipp_destroy()` frees the embedded `input_pixel_processor`.
- Callback implementations include cursor position/attributes, prescale programming, input LUT programming, and degamma mode setting.
- Uses `struct dc_cursor_position`, `struct dc_cursor_attributes`, `struct ipp_prescale_params`, `struct dc_gamma`, and `enum ipp_degamma_mode`.

## Control flow
Cursor updates lock cursor registers, program enable/position/hotspot or mode/size/surface address, then unlock. Attribute programming maps cursor color formats to hardware modes and writes monochrome colors when needed. Prescale first bypasses the block, writes RGB scale/bias, and if enabled clears bypass and bypasses the legacy LUT. Input LUT loading powers LUT memory when the register exists, enables RGB writes, configures 256-entry u0.12 mode, streams red/green/blue entries, powers memory back down, bypasses prescale, and enables legacy LUT. Degamma writes graph/cursor degamma modes, with a DCE6 variant that lacks `CURSOR2_DEGAMMA_MODE`.

## Dependencies
Depends on `dce_ipp.h`, `reg_helper.h`, `dm_services.h`, generated register metadata, generic IPP interfaces, cursor structures, gamma fixed-point rounding, and optional `CONFIG_DRM_AMD_DC_SI`.

## Integration points
Resource pools create per-pipe IPP objects and expose them through `struct input_pixel_processor`. Cursor updates, color management, and plane programming use the installed `ipp_funcs` callbacks as part of pipe programming.

## Risks
Cursor surface address programming order is hardware-required: high bits before low bits. Width/height are written as `value - 1`, so zero dimensions would underflow. LUT loading assumes `gamma->num_entries` matches hardware 256-entry mode expectations. Prescale and legacy LUT are mutually managed, so color pipeline changes must preserve their interaction.

## Test/build signals
Build signals include DCE IPP object compilation and SI conditional compilation. Runtime signals are correct cursor display/movement, no cursor register tearing during updates, expected LUT/gamma results, and proper sRGB degamma behavior. No file-local tests exist.
