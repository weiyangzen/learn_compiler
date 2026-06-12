# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_layer.c

## Purpose
This file implements DRM plane objects for the legacy sun4i backend pipeline. It creates primary/overlay planes, manages custom plane state, and updates backend or frontend-assisted layer programming during atomic commits.

## Important APIs/Data Structures
- `struct sun4i_layer` stores the DRM plane, backend pointer, and hardware layer id.
- `struct sun4i_layer_state` extends `drm_plane_state` with `uses_frontend`.
- `sun4i_layers_init()` allocates all backend planes and returns a sentinel-terminated plane array.
- Plane funcs implement reset, duplicate/destroy state, format modifier checks, and atomic helper entry points.
- Format tables distinguish full frontend-capable formats from backend-only formats.

## Control Flow
Plane initialization allocates one primary plane and the remaining overlay planes. Atomic update first cleans the hardware layer, then either configures the frontend for formats/modifiers requiring it or writes backend formats/buffers directly. It then updates coordinates, z-position, and enables the layer. Atomic disable turns the layer off and requests frontend teardown if the old state used the frontend.

## Dependencies
The file depends on DRM plane/atomic helpers, GEM atomic helper format handling, and local backend/frontend/sunxi engine helpers.

## Integration Points
The layer array is used by the sun4i engine/CRTC setup. It calls `sun4i_backend_*` functions for layer registers and `sun4i_frontend_*` functions when tiled or extended formats require preprocessing.

## Risks
Frontend usage is tracked in custom state, so incorrect duplicate/reset behavior can leak stale `uses_frontend` decisions. Format modifier support changes depending on whether a frontend exists. Frontend teardown is protected by `frontend_lock`, and commit ordering must stay compatible with backend vblank behavior.

## Test/Build Signals
Build signals include successful DRM plane initialization. Runtime signals are correct primary/overlay plane exposure, successful page flips with backend-only RGB formats, and successful frontend-assisted display for supported YUV or tiled modifiers.
