# Research: sources/linux/drivers/video/fbdev/wmt_ge_rops.h

## Purpose
This header is the compile-time switch for WonderMedia GE raster acceleration. It exposes accelerated fbdev hooks when the feature is built and software fallbacks when it is not.

## Important APIs/Data Structures
With `CONFIG_FB_WMT_GE_ROPS`, it declares `wmt_ge_fillrect()`, `wmt_ge_copyarea()`, and `wmt_ge_sync()`. Without that config, it defines inline wrappers: sync returns success, fillrect calls `sys_fillrect()`, and copyarea calls `sys_copyarea()`.

## Control Flow
There is no standalone runtime flow. The preprocessor selects either external accelerated symbols or inline software fallback functions at compile time.

## Dependencies
The declarations use `struct fb_info`, `struct fb_fillrect`, and `struct fb_copyarea`, so including code must already have appropriate fbdev declarations in scope.

## Integration Points
Framebuffer drivers can assign `wmt_ge_fillrect`, `wmt_ge_copyarea`, and `wmt_ge_sync` in `fb_ops` without surrounding each call site with its own Kconfig condition.

## Risks
The header assumes the caller includes fbdev definitions first; it does not include `<linux/fb.h>` itself. When acceleration is disabled, advertised hardware acceleration flags in a consumer driver would be misleading unless that driver also handles config state.

## Test/Build Signals
Build validation requires compiling consumers both with and without `CONFIG_FB_WMT_GE_ROPS`. Runtime validation for the fallback path is normal software fill/copy behavior; runtime validation for the enabled path is covered by `wmt_ge_rops.c`.
