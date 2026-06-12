# Research: sources/linux/drivers/video/fbdev/core/syscopyarea.c

## Purpose
`syscopyarea.c` provides the generic system-memory implementation of framebuffer packed-pixel rectangle copy. It is intended for framebuffers mapped into normal virtual address space.

## Important APIs and Data Structures
The exported API is `sys_copyarea(struct fb_info *p, const struct fb_copyarea *area)`. It delegates actual copying to the shared `fb_copyarea()` implementation included through `fb_copyarea.h`, with memory access behavior provided by `sysmem.h`.

## Control Flow
`sys_copyarea()` first warns once if the framebuffer is not marked `FBINFO_VIRTFB`, then calls `fb_copyarea(p, area)` to perform the rectangle copy using the generic packed-pixel routines.

## Dependencies
The file depends on framebuffer core types, `FBINFO_VIRTFB`, `fb_warn_once()`, bit-reversal configuration through `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE`, `sysmem.h`, and `fb_copyarea.h`.

## Integration Points
Framebuffer drivers can assign `sys_copyarea` to `fb_ops->fb_copyarea` when their screen memory is CPU-addressable system memory. fbcon and other fbdev clients reach it through `info->fbops->fb_copyarea()`.

## Risks
Using this helper on I/O memory or non-virtually-addressable framebuffers is warned because memory access assumptions may be wrong. Pixel bit order depends on `CONFIG_FB_SYS_REV_PIXELS_IN_BYTE`. Correctness also depends on the shared `fb_copyarea()` implementation handling overlapping source and destination rectangles.

## Test and Build Signals
Build signals include module/export success and configuration coverage with and without pixel bit reversal. Runtime signals include correct scrolling and rectangle moves on virtual framebuffers, a one-time warning when misused on non-`FBINFO_VIRTFB` devices, and no corruption for overlapping copies.
