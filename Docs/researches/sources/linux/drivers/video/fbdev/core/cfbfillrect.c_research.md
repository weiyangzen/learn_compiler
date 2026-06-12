# Research: sources/linux/drivers/video/fbdev/core/cfbfillrect.c

## Purpose
This file exports the generic packed-pixel rectangle-fill operation for framebuffers in I/O memory. It wraps the header implementation in `fb_fillrect.h` with state checks, optional sync, and misuse diagnostics.

## Important APIs and Data Structures
The exported API is `cfb_fillrect(struct fb_info *p, const struct fb_fillrect *rect)`. It operates on fbdev's `struct fb_fillrect`, using `rect->dx`, `dy`, `width`, `height`, `color`, and `rop`, and relies on `struct fb_address` from `cfbmem.h` for bit-addressed I/O memory access.

## Control Flow
The wrapper returns immediately unless the framebuffer is running. It warns once if `FBINFO_VIRTFB` indicates a system-memory framebuffer, synchronizes hardware through `fb_sync()` when available, and calls the inline `fb_fillrect()` implementation to clip and fill/invert the rectangle.

## Dependencies
It depends on fbdev core, bit-reversal support through `CONFIG_FB_CFB_REV_PIXELS_IN_BYTE`, I/O-memory access helpers, and the shared fill implementation in `fb_fillrect.h`.

## Integration Points
I/O-memory drivers use this helper through explicit `fb_ops` assignment or the default I/O-memory helper macros. fbcon clears cells and margins through this operation when no driver-specific acceleration overrides it.

## Risks
The helper trusts `fb_fillrect.h` for clipping and raster-operation details. Incorrect use on system-memory framebuffers can still proceed after a warning. Low-bit-depth packed pixels are sensitive to byte and bit ordering, especially with reversed-pixel configurations.

## Test and Build Signals
Build signals include `cfbfillrect.o` under `CONFIG_FB_CFB_FILLRECT` and available `cfb_fillrect` exports. Runtime signals include correct solid fills, `ROP_COPY` and invert behavior, clipping at display edges, sync before drawing on accelerated devices, and no fill while the framebuffer state is stopped.
