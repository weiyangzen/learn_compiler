# Research: sources/linux/drivers/video/fbdev/core/sysfillrect.c

## Purpose
`sysfillrect.c` provides the generic system-memory implementation of framebuffer packed-pixel rectangle fill. It is intended for virtual-addressable framebuffer memory.

## Important APIs and Data Structures
The exported API is `sys_fillrect(struct fb_info *p, const struct fb_fillrect *rect)`. It delegates to the shared `fb_fillrect()` implementation included through `fb_fillrect.h`, with access primitives supplied by `sysmem.h`.

## Control Flow
`sys_fillrect()` warns once if the framebuffer lacks `FBINFO_VIRTFB`, then calls `fb_fillrect(p, rect)` to perform the fill operation using the generic packed-pixel implementation.

## Dependencies
The file depends on framebuffer core types, `FBINFO_VIRTFB`, `fb_warn_once()`, optional bit reversal through `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE`, `sysmem.h`, and `fb_fillrect.h`.

## Integration Points
Framebuffer drivers can use `sys_fillrect` as `fb_ops->fb_fillrect` for CPU-accessible virtual framebuffer memory. fbcon calls it indirectly for clears, margin fills, blanking fallback, and rotated clear paths when selected by a driver.

## Risks
The helper assumes normal virtual memory access; using it for I/O memory can be unsafe or inefficient. Pixel packing and bit reversal must match the framebuffer format. Fill semantics depend on `struct fb_fillrect` fields such as color, ROP, dimensions, and offsets being validated by callers.

## Test and Build Signals
Build signals include module/export success and bit-reversal configuration coverage. Runtime signals include correct console clears and margin fills on virtual framebuffers, expected warnings for non-virtual use, and correct ROP/color behavior through generic `fb_fillrect()`.
