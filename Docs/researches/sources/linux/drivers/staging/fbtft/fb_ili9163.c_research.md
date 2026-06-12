# Research: sources/linux/drivers/staging/fbtft/fb_ili9163.c

## Purpose
Registers fbtft framebuffer support for the ILI9163 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ili9163`, display geometry `128x128`, compatible string `ilitek,ili9163`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, `set_var`, and `gamma_adj` callbacks. Includes compile-time panel offset selection for red versus black board variants.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ILI9163 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `ilitek,ili9163` or module aliases.

## Risks
The `__OFFSET` panel variant is compile-time selected; wrong variant causes shifted output. Gamma adjustment masks values to controller-supported bit widths.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ILI9163 LCD hardware.
