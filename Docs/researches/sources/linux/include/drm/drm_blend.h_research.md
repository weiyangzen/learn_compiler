# Research: sources/linux/include/drm/drm_blend.h

## Purpose
This header declares DRM plane blending, rotation, alpha, z-position, and CRTC background-color property helpers. It standardizes common KMS composition properties exposed on planes and CRTCs.

## Important APIs/data structures
- Blend mode constants define premultiplied, coverage, and pixel-none blending.
- `DRM_BLEND_ALPHA_OPAQUE` is the full opacity alpha value.
- `drm_rotation_90_or_270()` tests rotation flags for 90/270 degree cases.
- Property creation helpers cover alpha, rotation, mutable zpos, immutable zpos, blend mode, and CRTC background color.
- `drm_rotation_simplify()` reduces requested rotation to supported hardware flags.
- `drm_atomic_normalize_zpos()` computes normalized z-order across planes in an atomic state.

## Control flow
Drivers create properties during plane or CRTC initialization. Userspace sets property values through atomic state. Atomic check code can simplify rotation and normalize zpos before hardware programming, so commit code works with driver-valid composition state.

## Dependencies
The header includes Linux list/ctype support and `drm_mode.h`, and forward declares DRM device, CRTC, plane, and atomic state types. It depends on DRM mode rotation/reflection bit definitions and property infrastructure.

## Integration points
Plane init paths use these helpers to expose composition features to userspace. Atomic helper and driver check paths use zpos normalization and rotation simplification before programming plane blending or scanout hardware.

## Risks
Supported rotation masks must reflect hardware reality; otherwise userspace can select modes that fail late or render incorrectly. Zpos normalization changes relative ordering and must be rerun when plane membership changes. Blend mode exposure must match framebuffer alpha interpretation and hardware premultiplication support.

## Test/build signals
Compile coverage comes from plane drivers using property helpers. Runtime signals include atomic plane property tests, z-order composition tests, rotation/reflection tests, alpha blending checks, and visual validation of background color and blend mode behavior.
