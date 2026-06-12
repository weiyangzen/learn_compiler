# Research: sources/linux/drivers/staging/fbtft/fb_ili9486.c

## Purpose
Registers fbtft framebuffer support for the ILI9486 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ili9486`, display geometry `320x480`, compatible string `ilitek,ili9486`, and a `struct fbtft_display` containing a PiScreen-oriented default init sequence and `set_var` callback.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ILI9486 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `ilitek,ili9486` or module aliases.

## Risks
The comment says the init sequence matches PiScreen, so other ILI9486 panels may need different power/gamma settings. The sequence contains two sleep-out commands.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ILI9486 LCD hardware.
