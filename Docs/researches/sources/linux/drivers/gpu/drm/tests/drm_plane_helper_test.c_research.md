# Research: sources/linux/drivers/gpu/drm/tests/drm_plane_helper_test.c

## Purpose
This KUnit suite verifies `drm_atomic_helper_check_plane_state()` behavior for clipping, positioning, rotation/reflection, scaling limits, and invalid plane states.

## Important APIs/data structures
- A static `crtc_state` describes an enabled 1024x768 CRTC mode.
- `struct drm_check_plane_state_test` parameterizes source rectangle, destination CRTC rectangle, expected clipped rectangles, rotation, scaling limits, and whether positioning is allowed.
- `drm_plane_helper_init()` builds mock plane, framebuffer, and plane state objects for each parameter case.
- `check_src_eq()` and `check_crtc_eq()` compare helper-produced fixed-point source and integer destination rectangles.

## Control flow
For valid cases, the init function seeds a framebuffer of 2048x2048 and the requested plane state. The test calls `drm_atomic_helper_check_plane_state()`, expects success and `visible = true`, then validates the clipped source and destination. Invalid cases reuse the same setup but expect a negative return for disallowed positioning or out-of-range scaling.

## Dependencies
The file depends on KUnit, DRM atomic helper, framebuffer structs, mode definitions, and rectangle helpers. It does not need a full DRM device because it tests pure plane-state geometry behavior with mock structs.

## Integration points
The suite protects geometry contracts that real plane `atomic_check` callbacks rely on before programming hardware. It is especially relevant to drivers that delegate clipping and scale validation to common DRM helpers.

## Risks
The tests hard-code expected fixed-point rounding behavior, including edge cases near exact scale limits. Any intended rounding or clipping policy change in the helper will produce many failures and should be reviewed for driver compatibility.

## Test/build signals
The KUnit suite name is `drm_plane_helper`. Passing tests signal correct clipping to the 1024x768 CRTC, handling of rotation/reflection, exact up/down scaling limits, and rejection of invalid position/scale combinations.
