# Research: sources/linux/drivers/gpu/drm/sti/sti_gdp.h

## Purpose
`sti_gdp.h` exposes GDP plane construction to the compositor.

## Important APIs/Data Structures
The only API is `sti_gdp_create(struct drm_device *drm_dev, struct device *dev, int desc, void __iomem *baseaddr, unsigned int possible_crtcs, enum drm_plane_type type)`. It returns a DRM plane pointer. DRM device, Linux device, and plane type dependencies are declared through included DRM plane types and forward declarations.

## Control Flow
The header has no executable flow. It defines the creation boundary used by compositor bind while all GDP validation, DMA-node programming, and VTG synchronization remain hidden in `sti_gdp.c`.

## Dependencies
It includes Linux types and DRM plane declarations.

## Integration Points
`sti_compositor.c` invokes this function for every GDP descriptor and chooses primary or overlay plane type based on CRTC assignment. The resulting plane participates in CRTC atomic flush and mixer programming.

## Risks
Callers must provide a valid compositor-relative MMIO base and a correct possible-CRTC mask. A failed create returns `NULL`, leaving compositor bind to decide whether to continue.

## Test/Build Signals
Compile signals are successful linkage between compositor and GDP implementation. Runtime signals are GDP planes visible in DRM mode configuration and debugfs registration from plane late-register callbacks.
