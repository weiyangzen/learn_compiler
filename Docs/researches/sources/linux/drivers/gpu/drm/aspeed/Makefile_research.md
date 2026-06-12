# Research: sources/linux/drivers/gpu/drm/aspeed/Makefile

## Purpose
This Makefile composes the ASPEED GFX DRM module from its driver, CRTC/pipe, and output components.

## Important APIs/Data Structures
- `aspeed_gfx-y` lists `aspeed_gfx_drv.o`, `aspeed_gfx_crtc.o`, and `aspeed_gfx_out.o`.
- `obj-$(CONFIG_DRM_ASPEED_GFX) += aspeed_gfx.o` ties the composite object to Kconfig.

## Control Flow
There is no runtime control flow. The file controls build-time object aggregation.

## Dependencies
It depends on `CONFIG_DRM_ASPEED_GFX` being selected by Kconfig and on all three object files compiling with compatible internal interfaces.

## Integration Points
The resulting `aspeed_gfx` module contains platform probe/remove logic, simple display pipe callbacks, and connector creation.

## Risks
Omitting any object breaks symbol resolution: the driver file calls pipe/output init helpers, while the CRTC code depends on register definitions in the shared header.

## Test/Build Signals
Build the driver as built-in and module. Link errors would immediately reveal missing object membership or stale function declarations.
