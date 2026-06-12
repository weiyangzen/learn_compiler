# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_framebuffer.c

## Purpose
`sun4i_framebuffer.c` initializes DRM mode configuration for the Allwinner display engine and provides a custom atomic check sequence that normalizes plane z-position before plane validation.

## Important APIs/Data Structures
`sun4i_de_atomic_check()` is the central mode-config atomic check. `sun4i_de_mode_config_funcs` wires atomic check, atomic commit, and GEM framebuffer creation. `sun4i_de_mode_config_helpers` uses `drm_atomic_helper_commit_tail_rpm` for runtime-PM-aware commit tails. `sun4i_framebuffer_init()` installs these callbacks and max dimensions.

## Control Flow
`sun4i_framebuffer_init()` resets mode config, sets maximum width and height to 8192, and assigns mode config functions/helpers. During atomic commits, `sun4i_de_atomic_check()` first checks modeset state, then calls `drm_atomic_normalize_zpos()`, and finally checks planes.

## Dependencies
The file depends on DRM atomic helpers, blend/zpos helpers, GEM framebuffer helper, and local `sun4i_drv.h`/`sun4i_framebuffer.h`.

## Integration Points
`sun4i_drv_bind()` calls `sun4i_framebuffer_init()` after all components are bound and conflicting firmware framebuffers are removed. Backend atomic validation relies on normalized zpos values set here.

## Risks
Ordering is important: backend plane validation expects normalized zpos and pipe assignment to be stable. Max dimensions are broad global limits and do not reflect every hardware block's real per-plane constraints.

## Test/Build Signals
Build comes through `CONFIG_DRM_SUN4I`. Runtime tests should cover atomic commits with reordered zpos, multiple planes, modeset-plus-plane updates, and runtime PM commit tail behavior.
