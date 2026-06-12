# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_regamma_v.c

## Purpose
This file programs the underlay/video regamma lookup table and related gamma memory power controls for DCE11.

## Important APIs and Data Structures
- Exports `dce110_opp_program_regamma_pwl_v()`, `dce110_opp_power_on_regamma_lut_v()`, and `dce110_opp_set_regamma_mode_v()`.
- Consumes `struct pwl_params`, including custom floating-point region endpoints, gamma curve regions, and `rgb_resulted` register payloads.
- Uses `struct dce_transform` as the register-programming wrapper for the underlay transform block.

## Control Flow
`dce110_opp_program_regamma_pwl_v()` first programs gamma regions and segments, bypasses input gamma, powers on gamma correction memory, writes all PWL RGB base and delta entries, selects regamma mode, then returns memory control to automatic behavior. `program_pwl()` enables all three color write masks, resets the LUT index, and streams red, green, blue, and delta entries to `GAMMA_CORR_LUT_DATA`.

`power_on_lut()` toggles input-gamma and regamma memory power-disable fields and polls a few times for power-state acknowledgement. `dce110_opp_power_on_regamma_lut_v()` exposes lower-level direct power control for both gamma memories. `dce110_opp_set_regamma_mode_v()` is a stub.

## Dependencies
- Register headers `dce/dce_11_0_d.h` and `dce/dce_11_0_sh_mask.h`.
- Transform declarations from `dce110_transform_v.h`.
- Register access, delay, and bitfield helpers from `dm_services.h`.

## Integration Points
- Installed as transform callbacks by `dce110_transform_v.c`.
- Integrates with color-management PWL generation performed outside this file.
- Sequencing matters relative to input gamma bypass, CSC, and surface format programming.

## Risks
- The visible implementation of `configure_regamma_mode()` builds a `value` with the selected mode but writes `0`, which appears to bypass the requested mode.
- `dce110_opp_set_regamma_mode_v()` is unimplemented, so callers relying on mode-only changes will not affect hardware.
- The visible source contains duplicated tokens in region/LUT write code, which may be compile hazards.
- LUT power polling checks both input gamma and regamma fields even when only one may have been requested, making partial power-on calls fragile.

## Test and Build Signals
- Useful validation includes kernel compilation, programming a nontrivial PWL curve, verifying LUT memory power transitions, and checking final gamma output with CRC or visual test patterns.
- No tests were run for this research pass.
