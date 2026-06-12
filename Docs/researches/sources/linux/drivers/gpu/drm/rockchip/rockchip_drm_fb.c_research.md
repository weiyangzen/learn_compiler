# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_fb.c

## Purpose
`rockchip_drm_fb.c` implements Rockchip DRM framebuffer creation and mode-config initialization. It plugs Rockchip framebuffer creation into DRM GEM framebuffer helpers while adding AFBC metadata initialization when a framebuffer uses an AFBC modifier.

## Important APIs/Data Structures
- `rockchip_drm_fb_funcs` uses standard GEM framebuffer callbacks for destruction and handle creation, plus `drm_atomic_helper_dirtyfb`.
- `rockchip_mode_config_helpers` selects `drm_atomic_helper_commit_tail_rpm`, so atomic commits run through the runtime-PM-aware helper tail.
- `rockchip_fb_create()` allocates a `drm_afbc_framebuffer`, initializes it with `drm_gem_fb_init_with_funcs()`, and conditionally calls `drm_gem_fb_afbc_init()` when `mode_cmd->modifier[0]` is AFBC.
- `rockchip_drm_mode_config_init()` sets global mode limits, mode-config callbacks, helper callbacks, and normalized z-position handling.

## Control Flow
Framebuffer creation enters through `mode_config.funcs->fb_create`. The function allocates an AFBC-capable framebuffer wrapper, initializes GEM planes and DRM framebuffer state, then adds AFBC-specific layout metadata only when the requested modifier is AFBC. Mode configuration initialization sets conservative 4096x4096 default maximum framebuffer dimensions until VOP2 narrows those bounds later for newer hardware.

## Dependencies
- Uses DRM framebuffer, GEM framebuffer, AFBC, atomic, damage, and probe helpers.
- Includes `rockchip_drm_drv.h` for shared driver state and `rockchip_drm_gem.h` because framebuffer objects are expected to be Rockchip GEM objects later consumed by scanout.
- Depends on kernel allocation helpers and DRM fourcc modifier helpers.

## Integration Points
- Called by the main Rockchip DRM driver during device mode-config setup through `rockchip_drm_mode_config_init()`.
- VOP and VOP2 plane update paths later retrieve `fb->obj[]`, pitches, offsets, formats, and modifiers established by this creation path.
- AFBC framebuffer metadata created here is validated and programmed by VOP/VOP2 AFBC-specific plane logic.

## Risks
- The allocation always uses `drm_afbc_framebuffer`, even for linear buffers; this is intentional but any lifetime change must preserve `drm_framebuffer_put()`/`kfree()` balance on init failures.
- Only `modifier[0]` is checked for AFBC. Multi-plane modifier inconsistencies rely on DRM framebuffer helper validation.
- The default 4096x4096 max dimensions may be too broad for some legacy hardware and is later overridden by VOP2 only after VOP2 bind.

## Test/Build Signals
- Build should catch mismatches with DRM framebuffer helper API signatures.
- Runtime AddFB tests should cover linear and AFBC modifiers, invalid GEM handles, invalid AFBC layouts, and dirtyfb paths.
- Atomic modeset/plane tests should confirm normalized zpos and runtime-PM commit tail behavior remain compatible with VOP/VOP2.
