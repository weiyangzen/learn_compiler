# Research: sources/linux/drivers/video/fbdev/hitfb.c

## Purpose
This file implements an fbdev driver for the Hitachi HD64461 LCD controller. It exposes the existing LCD mode, supports 8 and 16 bpp, hardware-assisted fill/copy, y-panning, palette/pseudo-palette updates, blanking, and suspend/resume.

## Important APIs/data structures
- `hitfb_var` and `hitfb_fix` are initialized from HD64461 registers at probe.
- `hitfb_readw()`/`hitfb_writew()` wrap direct register accesses to HD64461 offsets.
- Acceleration helpers wait for the graphics engine, set destination, start fills, and execute bitblt copies.
- fbdev callbacks include `hitfb_check_var()`, `hitfb_set_par()`, `hitfb_setcolreg()`, `hitfb_blank()`, `hitfb_sync()`, `hitfb_pan_display()`, `hitfb_fillrect()`, and `hitfb_copyarea()`.
- PM callbacks blank and manipulate HD64461 standby/clock bits.

## Control flow
Module init registers the platform driver and a matching simple platform device. Probe reads LCD line length, vertical display size, and pixel format from HD64461 registers, derives fbdev geometry and visual, allocates `fb_info` with pseudo palette storage, maps `screen_base` to the fixed framebuffer address, allocates cmap, and registers fbdev. Mode validation keeps the hardware x/y resolution fixed but adjusts bpp and virtual height to available memory. Set-par programs line length and pixel-format bits. Drawing callbacks use the accelerator when possible. Suspend blanks LCD and sets standby; resume clears standby bits and unblanks.

## Dependencies
The file depends on platform devices, fbdev, SuperH/HD64461 architecture headers, direct MMIO offsets, `cfb_imageblit`, and CPU DAC/board-specific includes.

## Integration points
The platform driver/device name is `hitfb`. It integrates with fbdev as a fixed hardware mode driver with y-pan/fillrect/copyarea acceleration flags. The framebuffer and MMIO physical offsets are hard-coded through HD64461 macros.

## Risks
The driver relies on architecture-specific fixed virtual/physical addressing and casts offsets directly to `__iomem`. Acceleration helpers busy-wait on hardware status without timeout. Mode setting cannot change x/y resolution, so userspace requests are silently normalized. PM paths call `hitfb_blank()` with a NULL info pointer, which works only because blanking does not dereference it.

## Test/build signals
Build requires HD64461 architecture support. Runtime signals include correct probe-derived geometry, working 8/16 bpp palette behavior, y-panning updates to `HD64461_LCDCBAR`, accelerated fills/copies completing after `hitfb_sync()`, and suspend/resume restoring visible output.
