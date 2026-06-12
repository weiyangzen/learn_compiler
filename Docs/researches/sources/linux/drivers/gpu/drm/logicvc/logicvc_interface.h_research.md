# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_interface.h

## Purpose
Declares the LogiCVC interface wrapper around DRM encoder/connector plus optional panel and bridge pointers.

## Important APIs/Data Structures
Defines `struct logicvc_interface` with `drm_encoder`, `drm_connector`, `drm_panel *`, and `drm_bridge *`. Exposes initialization and CRTC attachment helpers.

## Control Flow
No executable control flow is present. It gives other files the type needed to access connector display information and encoder routing.

## Dependencies
Depends on DRM bridge, connector, encoder, and panel headers.

## Integration Points
Used by `logicvc_drm.c` for initialization and by `logicvc_crtc.c` for bus flag polarity decisions through `logicvc->interface`.

## Risks
The struct contains both connector and bridge/panel members, but not all are active for every topology. Consumers must check pointer presence before use.

## Test/Build Signals
Compile-time signal is shared type compatibility. Runtime signal is non-null `logicvc->interface` after successful probe.
