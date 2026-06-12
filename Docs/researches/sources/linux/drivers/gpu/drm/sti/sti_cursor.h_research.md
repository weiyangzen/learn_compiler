# Research: sources/linux/drivers/gpu/drm/sti/sti_cursor.h

## Purpose
`sti_cursor.h` exposes cursor-plane creation to the compositor while keeping the cursor implementation private.

## Important APIs/Data Structures
The only declared API is `sti_cursor_create(struct drm_device *drm_dev, struct device *dev, int desc, void __iomem *baseaddr, unsigned int possible_crtcs)`, returning a DRM plane pointer or `NULL`. DRM and device types are forward-declared.

## Control Flow
The header has no executable flow. It defines the constructor boundary used when compositor bind reaches the cursor subdevice descriptor.

## Dependencies
It depends on DRM plane/device types and an MMIO base address from the compositor register map.

## Integration Points
`sti_compositor.c` calls this function, then passes the resulting plane as the CRTC cursor plane. `sti_crtc.c` later handles status transitions set by the cursor implementation.

## Risks
The API returns only a generic `struct drm_plane *`, so callers cannot inspect partial initialization details. A `NULL` return must be handled as a missing cursor plane.

## Test/Build Signals
Compile coverage comes from compositor including this header and linking `sti_cursor_create()`. Runtime validation is cursor plane presence in DRM mode configuration and cursor debugfs registration after late plane registration.
