# Research: sources/linux/drivers/video/fbdev/core/fb_draw.h

## Purpose
This header provides common bit-address and bit-manipulation primitives for packed-pixel framebuffer drawing. Copy, fill, and image blit helpers use it to move bit addresses, compose masked writes, and handle pixel-order reversal.

## Important APIs and Data Structures
Key helpers include `fb_address_move_long()`, `fb_address_forward()`, `fb_address_backward()`, `fb_comp()`, `fb_modify_offset()`, `fb_palette()`, `fb_left()`, `fb_right()`, `fb_reverse_bits_long()`, `fb_reverse_long()`, `fb_pixel_mask()`, and `fb_reverse_init()`. `struct fb_reverse` records byte/pixel reversal behavior for the active framebuffer.

## Control Flow
The header has inline-only flow. Drawing algorithms initialize reversal state from `fb_info`, compute masks and shifts for the current bpp, read/modify/write words through backend accessors, and use left/right packing helpers that adapt to CPU endianness.

## Dependencies
It depends on `struct fb_info`, endian macros, `BITS_PER_LONG`, optional architecture bit-reversal support, optional `FB_REV_PIXELS_IN_BYTE`, and backend-defined `struct fb_address` plus read/write primitives.

## Integration Points
`fb_copyarea.h`, `fb_fillrect.h`, and `fb_imageblit.h` include or rely on these helpers for their packed-pixel algorithms. It is shared by I/O-memory and system-memory drawing backends.

## Risks
Endian and reversal logic is central to low-bpp correctness, so small changes can invert pixels or corrupt neighboring pixels. The helper assumes callers pass valid bit offsets and masks. Incorrect palette selection can affect pseudo-color image expansion.

## Test and Build Signals
Build signals include successful cfb/sys helper compilation across endian and word-size combinations. Runtime signals include correct rendering on 1/2/4 bpp displays, correct behavior when pixel order is reversed within bytes, and no corruption at unaligned rectangle/image boundaries.
