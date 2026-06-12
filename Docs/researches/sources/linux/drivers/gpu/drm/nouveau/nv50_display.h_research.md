# Research: sources/linux/drivers/gpu/drm/nouveau/nv50_display.h

## Purpose
Declares the NV50 display creation entry point used by Nouveau display initialization.

## Important APIs/data structures
The single public API is `nv50_display_create(struct drm_device *)`. The header includes `nouveau_display.h` and `nouveau_reg.h` so users have display and register context.

## Control flow
Callers include this header when selecting or initializing the NV50+ display implementation and then invoke `nv50_display_create()` with the DRM device.

## Dependencies
Depends on DRM device definitions and Nouveau display/register headers.

## Integration points
Referenced by fence files for display-related interrupt naming/compatibility and by the actual NV50 display implementation elsewhere in the driver tree.

## Risks
This is a thin declaration header, so the main risk is include coupling: broad includes can hide missing dependencies in users, and signature drift would break display bring-up.

## Test/build signals
Build confirms the declaration matches the display implementation. Runtime validation belongs to display initialization, modeset, hotplug, and vblank/fence interrupt paths.
