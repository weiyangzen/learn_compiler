# Research: sources/linux/drivers/staging/fbtft/fb_st7789v.c

## Purpose
Registers fbtft framebuffer support for the ST7789V LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_st7789v`, display geometry `240x320`, compatible string `sitronix,st7789v`, and a `struct fbtft_display` containing `init_display`, TE-line setup, custom `write_vmem`, `set_var`, `set_gamma`, and `blank` callbacks. Uses a completion and IRQ for the panel tearing-effect line when available.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur. VMEM writes can wait for TE synchronization before transferring screen data.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ST7789V LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `sitronix,st7789v` or module aliases.

## Risks
The TE GPIO/IRQ path can block updates if completion signaling is misconfigured. Timing, gamma, and blanking are panel-sensitive.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ST7789V LCD hardware.
