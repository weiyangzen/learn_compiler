# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dpp.h

## Purpose
`dpp.h` defines the Display Pipe and Plane processing abstraction. DPP handles per-plane pixel processing: scaling, cursor compositing, color keying, format conversion, input CSC, degamma/regamma, gamut remap, 3D LUT/shaper/blend LUT, HDR multiplier, and histogram controls.

## Important APIs/data structures
`union defer_reg_writes` tracks deferred disabling of blend LUT, 3D LUT, shaper, gamcor, and DSCL. `struct dpp` stores the function table, context, instance, caps, gamma parameters, cursor attributes, deferred writes, shaper params, color-management bypass flag, cursor offload state, and DPP cursor caches.

`struct dpp_input_csc_matrix` and the static matrix table provide default input CSC coefficients for SRGB, limited SRGB, YCbCr 601/709, BT.2020 YCbCr, and BT.2020 RGB limited. Other data structs describe gamut CSC adjustment, color keyer params, alpha 2-bit LUT, DPP color state, register state, and CM bias.

`struct dpp_funcs` exposes LUT programming, pre-degamma, CM dealpha/bias, state reads, reset, scaler programming, pixel storage depth, tap selection, gamut remap/default CSC/custom CSC, regamma power/config/programming, bias/scale, degamma/input LUT, DPP setup/full bypass, cursor attributes/position/matrix, HDR multiplier, deferred update, blend/shaper/3D LUTs, alpha keyer, gamut readback, forced cursor disable, and CM histogram control/read.

## Control flow
Plane programming configures format/input CSC, scaling, color pipeline, cursor state, and optional LUTs before the plane is blended. Deferred-update flows batch register changes and apply them through `dpp_deferred_update`.

## Dependencies
The header includes `transform.h` and `cursor_reg_cache.h` and uses many DC color, gamma, scaler, cursor, and LUT types from the display core.

## Integration points
`plane_resource` and `resource_pool` own DPP objects. HWSS calls DPP functions from plane setup, color update, cursor update, and block-sequence operations.

## Risks
Color programming is order-sensitive and hardware-specific. The source contains a suspicious duplicated `dpp_set_gamut_remap` line, so compilation is an important signal. Matrix coefficients and LUT bank selection must match hardware expectations to avoid visible color errors.

## Test/build signals
Build signals include DPP implementation vtable coverage. Runtime signals include correct scaling, pixel formats, cursor behavior, HDR/SDR color, gamut remap, LUT programming, histogram reads, and no regressions during deferred updates or cursor offload.
