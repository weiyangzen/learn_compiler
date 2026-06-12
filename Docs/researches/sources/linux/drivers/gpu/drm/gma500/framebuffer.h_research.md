# Research: sources/linux/drivers/gpu/drm/gma500/framebuffer.h

## Purpose
This header provides the small framebuffer/display helper declaration needed by GMA500 modeset setup.

## Important APIs/Data Structures
It includes `psb_drv.h` and declares `gma_connector_clones(struct drm_device *dev, int type_mask)`, which computes encoder clone masks for connector setup.

## Control Flow
The header has no executable flow. `framebuffer.c` calls the declared helper while iterating connectors after chip output initialization.

## Dependencies
It depends on PSB/GMA private driver types and DRM device declarations from `psb_drv.h`.

## Integration Points
`framebuffer.c` uses this declaration in `psb_setup_outputs`. Other display files include this header when they need framebuffer/display setup declarations.

## Risks
The header exposes only one helper, so callers still depend on broader private headers for most framebuffer and connector types. Any mismatch in the actual `gma_connector_clones` implementation will appear at link or compile time.

## Test/Build Signals
Build success confirms the declaration matches the implementation outside this subset. Runtime signal is correct possible-clone assignment for CRT/HDMI clone masks during output setup.
