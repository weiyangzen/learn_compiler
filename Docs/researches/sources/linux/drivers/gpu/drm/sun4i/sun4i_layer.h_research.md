# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_layer.h

## Purpose
This header declares the legacy sun4i DRM plane structures and the plane-array initialization API used by the backend engine.

## Important APIs/Data Structures
- `struct sun4i_layer` embeds `struct drm_plane` and records driver/backend references plus the hardware layer id.
- `struct sun4i_layer_state` embeds `struct drm_plane_state` and adds `pipe` and `uses_frontend` metadata.
- `plane_to_sun4i_layer()` and `state_to_sun4i_layer_state()` provide container conversions.
- `sun4i_layers_init()` creates the plane list for a `sunxi_engine`.

## Control Flow
The header itself has no runtime control flow. It defines the state and conversion contracts used by `sun4i_layer.c` during DRM plane initialization, state reset/duplication, and atomic update/disable paths.

## Dependencies
The header forward-declares `struct sunxi_engine` and relies on DRM plane/state types being visible to including translation units.

## Integration Points
It is consumed by the legacy sun4i backend pipeline and CRTC setup code. The `uses_frontend` field links plane state to frontend-assisted rendering decisions in `sun4i_layer.c`.

## Risks
Because these structs embed DRM base objects, their layout is part of the local container-of contract. Any new state fields must be copied and destroyed consistently in the plane state helpers.

## Test/Build Signals
Build signal is successful inclusion wherever planes are created or state is converted. Runtime coverage comes indirectly from plane reset, duplicate, atomic update, and disable paths using the declared structures.
