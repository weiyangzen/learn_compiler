# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_csc.h

## Purpose
This header declares CSC register offsets, coefficient/control macros, and the public CSC configuration helper for sun8i mixer layers.

## Important APIs/Data Structures
- CCSC offset macros describe mixer0, mixer1, and D1 mixer layouts.
- `SUN8I_CSC_CTRL()` and `SUN8I_CSC_COEFF()` compute control and coefficient registers from a base offset.
- `SUN8I_CSC_CTRL_EN` enables a CSC unit.
- `sun8i_csc_config(struct sun8i_layer *layer, struct drm_plane_state *state)` programs or disables CSC for a layer.

## Control Flow
The header has no executable flow. Its macros are used by `sun8i_csc.c` to compute register addresses during layer updates.

## Dependencies
It includes DRM color management declarations and forward-declares DRM plane state and `struct sun8i_layer`.

## Integration Points
Layer implementation files include this header when they need to update CSC after framebuffer format or color encoding changes.

## Risks
Address macros are simple arithmetic, so incorrect base selection by caller writes unrelated mixer registers. The header exposes only the high-level config API, so callers rely on `sun8i_csc.c` to infer mode from plane state.

## Test/Build Signals
Build signal is successful inclusion from mixer layer files. Runtime coverage is observed through YUV plane display and CSC register programming.
