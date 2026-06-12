# Research: sources/linux/drivers/video/fbdev/omap/lcd_palmte.c

## Purpose
This file is a minimal legacy OMAP framebuffer panel descriptor for the Palm Tungsten E. It supplies fixed timing, signal polarity, geometry, bpp, and data-line metadata to the common `omapfb` driver.

## Important APIs/Data Structures
The only substantive data object is `static struct lcd_panel palmte_panel`. It names the panel `palmte`, sets TFT and signal inversion flags, declares 16 data lines, 8 bpp, 320x320 resolution, 12 MHz pixel clock, and porch/sync timing values.

## Control Flow
The platform driver's `palmte_panel_probe()` calls `omapfb_register_panel(&palmte_panel)` and returns success. There are no panel enable, disable, backlight, or cleanup callbacks in this file; all runtime control is handled by the common OMAP framebuffer and LCD controller path.

## Dependencies
The file depends on `omapfb.h` for `struct lcd_panel`, configuration flags, and panel registration. It uses the Linux platform-driver module helper. The platform device must be named `lcd_palmte` for binding.

## Integration Points
Once registered, `omapfb_main.c` consumes the panel descriptor during delayed framebuffer initialization. `lcdc.c` uses the timing and signal flags to program the OMAP1 internal LCD controller registers.

## Risks
There is no GPIO or regulator sequencing, so the board must provide LCD power/reset externally or through other board code. Because `bpp` is 8, palette handling in `lcdc.c` is exercised; timing mistakes can affect CLUT and DMA setup. The descriptor is static and has no device-tree parsing.

## Test/Build Signals
Build requires the legacy OMAP fbdev panel configuration for PalmTE. Runtime confirmation is the platform driver binding, `omapfb` reporting panel `palmte`, and a visible 320x320 8-bpp framebuffer with correct sync polarity.
