# Research: sources/linux/drivers/staging/fbtft/fb_st7735r.c

## Purpose
Registers fbtft framebuffer support for the ST7735R LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_st7735r`, display geometry `128x160`, compatible string `sitronix,st7735r`, and a `struct fbtft_display` containing a default MIPI-style init sequence, `set_var`, and `set_gamma` callbacks.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ST7735R LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `sitronix,st7735r` or module aliases.

## Risks
Panel variants often need column/row offsets that are not represented in this file. Gamma values are two 16-entry curves and must match ST7735R constraints.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ST7735R LCD hardware.
