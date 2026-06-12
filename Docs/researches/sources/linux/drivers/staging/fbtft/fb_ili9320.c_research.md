# Research: sources/linux/drivers/staging/fbtft/fb_ili9320.c

## Purpose
Registers fbtft framebuffer support for the ILI9320 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ili9320`, display geometry `240x320`, compatible string `ilitek,ili9320`, and a `struct fbtft_display` containing `read_devicecode`, `init_display`, `set_addr_win`, `set_var`, and `set_gamma` callbacks. Reads a device code before running the fixed register initialization sequence.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ILI9320 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `ilitek,ili9320` or module aliases.

## Risks
The register sequence assumes classic ILI9320-style GRAM registers. Device-code reads and rotation-specific GRAM coordinates can fail on clones.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ILI9320 LCD hardware.
