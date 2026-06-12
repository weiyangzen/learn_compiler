# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_fb.h

## Purpose
`rockchip_drm_fb.h` is the public local header for Rockchip framebuffer mode-configuration setup. It exposes a single initializer used by the Rockchip DRM driver to install framebuffer creation and atomic commit callbacks.

## Important APIs/Data Structures
- `rockchip_drm_mode_config_init(struct drm_device *dev)` initializes DRM mode-config limits, framebuffer creation callbacks, helper callbacks, and z-position normalization.
- The header contains only an include guard and function declaration, so it deliberately avoids exposing framebuffer internals.

## Control Flow
The header participates in control flow by declaring the mode-config initializer. The main DRM device setup calls this function before userspace can create framebuffers or perform atomic commits; after that, DRM core invokes the callbacks installed by the implementation.

## Dependencies
The function signature depends on `struct drm_device`; the header relies on callers having a visible declaration from DRM headers or a compatible forward declaration. Its implementation depends on DRM GEM framebuffer helpers and AFBC support.

## Integration Points
- Included by framebuffer implementation and Rockchip DRM setup code.
- Indirectly connects userspace `ADDFB2` requests to Rockchip GEM scanout objects and VOP/VOP2 plane programming.

## Risks
- Because the header exposes only one initializer, changes to framebuffer behavior must be made in the `.c` implementation without expanding this API unnecessarily.
- Call ordering matters: using framebuffer creation before `rockchip_drm_mode_config_init()` would leave Rockchip-specific callbacks unset.

## Test/Build Signals
- Header compile coverage is provided by any Rockchip DRM build that includes framebuffer setup.
- A simple build failure will reveal signature drift if DRM core mode-config initialization expectations change.
- Runtime signals are framebuffer creation and atomic commit success through the callbacks installed by the initializer.
