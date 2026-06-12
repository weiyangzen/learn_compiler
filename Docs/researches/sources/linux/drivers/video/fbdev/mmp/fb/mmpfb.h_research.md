# Research: sources/linux/drivers/video/fbdev/mmp/fb/mmpfb.h

## Purpose

`mmpfb.h` defines the private state for the Marvell MMP fbdev frontend and its default framebuffer allocation size.

## Important APIs/Data Structures

`struct mmpfb_info` stores device/name identifiers, the associated `fb_info`, selected output `fb_videomode`, input and output pixel formats, coherent framebuffer CPU/DMA addresses and size, MMP overlay/path pointers, a mutex, and a 16-entry pseudo-palette. `MMPFB_DEFAULT_SIZE` is a page-aligned double-buffer size for 1920x1080x32.

## Control Flow

The header has no executable flow. It supplies state consumed by `mmpfb.c`.

## Dependencies

It includes `video/mmp_disp.h` for MMP path/overlay types and `<linux/fb.h>` for fbdev structures. `PAGE_ALIGN` is used in the default-size macro through kernel headers already available to consumers.

## Integration Points

The structure ties the fbdev layer to the shared MMP display framework: `path` and `overlay` point to objects registered by the controller driver, while `fb_start_dma` is programmed as the overlay scanout address.

## Risks

`fb_size` is an `int`, which is adequate for the current default but less future-proof than `size_t`. The default allocation is large for small panels. Lifetime of path and overlay pointers is external to this structure.

## Test/Build Signals

Build signals are successful inclusion by `mmpfb.c`. Runtime signals include correct DMA address programming from `fb_start_dma`, pseudo-palette use for truecolor, and enough allocated memory for double-buffered modes.
