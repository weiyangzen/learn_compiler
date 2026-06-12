# Research: sources/linux/drivers/video/fbdev/atafb.h

## Purpose

`atafb.h` is the small internal interface between the core Atari framebuffer driver and its depth-specific software blitters. It declares copy, rectangle-fill, and font-line-fill entry points for monochrome and Atari interleaved-planar 2-, 4-, and 8-plane formats.

## Important APIs and Data Structures

- `atafb_mfb_copyarea()`, `atafb_mfb_fillrect()`, and `atafb_mfb_linefill()` handle 1 bpp packed monochrome framebuffer operations.
- `atafb_iplan2p2_*`, `atafb_iplan2p4_*`, and `atafb_iplan2p8_*` handle Atari interleaved bitplane formats with 2-byte interleave and 2, 4, or 8 planes.
- All functions accept `struct fb_info *info` and `u_long next_line`, making the core driver responsible for clipping and current stride selection.
- Coordinates use integer pixel positions, and `width`/`height` are already clipped by the caller.

## Control Flow

There is no executable control flow in this header. Runtime dispatch happens in `atafb.c`: `atafb_fillrect()`, `atafb_copyarea()`, and `atafb_imageblit()` choose one of these functions based on `info->var.bits_per_pixel`. The depth-specific C files then include this header so their definitions match the prototypes consumed by the core driver.

## Dependencies

The declarations require fbdev types such as `struct fb_info` and integer aliases such as `u32`, `u8`, and `u_long`; the including C files provide the needed kernel headers before or alongside this header. The header is tightly coupled to `atafb.c` and the four implementation files in this group.

## Integration Points

- Included by `atafb.c` for drawing dispatch.
- Included by `atafb_mfb.c`, `atafb_iplan2p2.c`, `atafb_iplan2p4.c`, and `atafb_iplan2p8.c` to keep implementations consistent with the core driver.
- Function signatures encode the local framebuffer contract: the core clips rectangles and passes a stride, while blitters perform raw framebuffer writes.

## Risks

- The prototypes do not carry explicit bounds or format metadata beyond `next_line`; implementations assume the caller supplied valid, clipped regions.
- Any signature change must be synchronized across all depth-specific implementations and the dispatcher in `atafb.c`.
- The header does not include `<linux/fb.h>` itself, so standalone inclusion without prior type declarations would fail.

## Test and Build Signals

- A normal Atari framebuffer build should catch prototype drift between this header and the implementation files.
- Functional signals are correct fbcon drawing across 1, 2, 4, and 8 bpp modes, especially for copy overlap, left/right partial columns, and font glyph line filling.
