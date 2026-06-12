# Research: sources/linux/drivers/video/fbdev/core/sysimgblt.c

## Purpose
This file provides the system-memory wrapper for packed-pixel framebuffer image drawing. It exposes `sys_imageblit()` as the virtual-memory variant of fbdev image blitting and delegates the actual glyph/image expansion to the shared `fb_imageblit()` helper.

## Important APIs/Data Structures
`sys_imageblit(struct fb_info *p, const struct fb_image *image)` is the exported API. It consumes the standard fbdev `struct fb_info` and `struct fb_image` objects and relies on `sysmem.h` plus `fb_imageblit.h` for virtual-memory access primitives and generic imageblit logic.

## Control Flow
The function checks whether `FBINFO_VIRTFB` is set on the framebuffer. If not, it emits a one-time fbdev warning because the sys helper expects `screen_buffer`-style virtual framebuffer memory. It then calls `fb_imageblit(p, image)` unconditionally.

## Dependencies
The file depends on `<linux/fb.h>`, module/export support, bit-reversal support, and the local `sysmem.h` and `fb_imageblit.h` implementation headers. `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE` controls whether `FB_REV_PIXELS_IN_BYTE` is defined before including the generic image blitter.

## Integration Points
Framebuffer drivers that use system memory helpers can install `sys_imageblit` in their `fb_ops` image path. The symbol is exported for use outside this compilation unit.

## Risks
The helper only warns for non-virtual framebuffers; it does not prevent unsafe use. Correctness therefore depends on callers pairing it with framebuffer memory that can be accessed through the `sysmem.h` virtual-memory primitives.

## Test/Build Signals
Build coverage requires fbdev core imageblit support and this file's module/export dependencies. Runtime signals are successful console glyph rendering through `sys_imageblit()` and absence of the one-time warning on framebuffers that correctly set `FBINFO_VIRTFB`.
