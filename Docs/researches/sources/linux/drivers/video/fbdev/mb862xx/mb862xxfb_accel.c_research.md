# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xxfb_accel.c

## Purpose

`mb862xxfb_accel.c` installs hardware-accelerated fbdev drawing operations for MB862xx controllers, primarily using the geometry/draw FIFO to accelerate fill rectangles, copy areas, and image blits.

## Important APIs/Data Structures

The public API is `mb862xxfb_init_accel(struct fb_info *info, struct fb_ops *fbops, int xres)`. Internals build FIFO command arrays using GDC command/type macros from `mb862xxfb_accel.h`, and access controller registers through `struct mb862xxfb_par`.

## Control Flow

`mb862xxfb_init_accel()` chooses software CFB helpers for 32 bpp and hardware callbacks otherwise. The hardware callbacks clip requests to virtual resolution, translate fbdev operations to command words, and call `mb862xxfb_write_fifo()`, which polls FIFO capacity and writes commands to the geometry input FIFO.

## Dependencies

The file depends on fbdev operation structures, CFB fallback helpers, MB862xx private state, display/draw register macros, acceleration command macros, endian conversion for 1 bpp image data, and DMA-capable allocation for temporary command buffers.

## Integration Points

The main driver calls `mb862xxfb_init_accel()` from `mb862xxfb_set_par()` for Coral-P hardware. It mutates the shared `mb862xxfb_ops` table and sets `FBINFO_HWACCEL_*` flags and `fix.accel`.

## Risks

`mb862xxfb_write_fifo()` uses a static `free` counter shared across devices and calls, which is unsafe for multiple adapters or concurrent operations. 32 bpp falls back to software. Some image-blit paths allocate command buffers with `GFP_DMA`; allocation failure silently falls back to software. Hardware clipping is avoided due to card-specific behavior.

## Test/Build Signals

Build signals require `CONFIG_FB_MB862XX_ACCEL`. Runtime signals include fbcon text and rectangle operations rendering correctly, FIFO not stalling, software fallback for 32 bpp, and correct colors through pseudo-palette expansion.
