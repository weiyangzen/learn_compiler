# Research: sources/linux/drivers/video/fbdev/core/cfbcopyarea.c

## Purpose
This file exports the generic packed-pixel area-copy operation for framebuffers located in I/O memory. It is the public wrapper around the inline implementation in `fb_copyarea.h` with I/O-memory accessors from `cfbmem.h`.

## Important APIs and Data Structures
The exported API is `cfb_copyarea(struct fb_info *p, const struct fb_copyarea *area)`. It consumes fbdev's `struct fb_copyarea` rectangle and `struct fb_info`, while the actual copy logic uses `struct fb_address` and bit-order helpers from the included headers.

## Control Flow
`cfb_copyarea()` first ignores requests when the framebuffer is not running. It warns once if the framebuffer is flagged as virtual/system memory, calls the driver's `fb_sync()` hook if present, then delegates to `fb_copyarea()` to perform direction-aware bit copying.

## Dependencies
The file depends on `CONFIG_FB_CFB_COPYAREA`, fbdev core types, `fb_mem*` I/O helpers, optional `CONFIG_FB_CFB_REV_PIXELS_IN_BYTE`, and the header-only copy implementation.

## Integration Points
Drivers can set `.fb_copyarea = cfb_copyarea` directly or select `FB_IOMEM_HELPERS`/default I/O-memory operation macros that reference it. fbcon uses this path for scrolling when no hardware-specific copy acceleration is supplied.

## Risks
Using this helper on `FBINFO_VIRTFB` buffers is a misuse and only warns; the write/read accessors still assume I/O memory semantics. Correct overlap handling is delegated to `fb_copyarea.h`, so changes there affect this exported symbol.

## Test and Build Signals
Build signals include the `cfbcopyarea.o` object under `CONFIG_FB_CFB_COPYAREA` and resolution of `cfb_copyarea` for I/O-memory drivers. Runtime signals include correct overlapping scroll copies, clipping to framebuffer boundaries, low-bpp pixel-order behavior when reversal is enabled, and no drawing while `FBINFO_STATE_RUNNING` is false.
