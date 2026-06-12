# Research: sources/linux/drivers/gpu/drm/drm_crtc_helper_internal.h

## Purpose
`drm_crtc_helper_internal.h` declares private helper-module interfaces shared inside the DRM KMS helper implementation. It keeps probe-helper and CRTC-helper internals out of driver-facing headers.

## Important APIs/Data Structures
- `drm_crtc_mode_valid()`, `drm_encoder_mode_valid()`, and `drm_connector_mode_valid()` validate modes against CRTC, encoder, and connector constraints.
- `drm_connector_get_single_encoder()` returns the sole possible encoder for simple connectors.
- Forward declarations cover DRM connector, CRTC, display mode, encoder, and modeset acquire context types.

## Control Flow
The header is declarative. The relevant runtime flow is that helper implementations can validate display modes at each routing layer and can fall back to a single-encoder connector path when no driver-specific best-encoder callback is needed.

## Dependencies
It depends only on forward declarations and `enum drm_mode_status`, minimizing include coupling among helper source files.

## Integration Points
`drm_crtc_helper.c` uses `drm_connector_get_single_encoder()`, while probe helper code provides the validation functions. This header forms the private contract between those helper compilation units.

## Risks
These declarations are internal and not exported as driver API. Adding declarations here can create hidden coupling between helper files if not kept narrow. The single-encoder helper is only valid when `possible_encoders` has at most one bit.

## Test/Build Signals
Build failures here usually indicate mismatched function signatures between helper implementation files. Mode validation tests should exercise connector/encoder/CRTC rejection paths through the probe helper layer.
