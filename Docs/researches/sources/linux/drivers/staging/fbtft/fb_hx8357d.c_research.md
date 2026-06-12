# Research: sources/linux/drivers/staging/fbtft/fb_hx8357d.c

## Purpose
Registers fbtft framebuffer support for the HX8357D LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_hx8357d`, display geometry `320x480`, compatible string `himax,hx8357d`, and a `struct fbtft_display` containing `init_display` and `set_var` callbacks plus two 14-entry gamma metadata fields.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for HX8357D LCD. Uses command definitions from `fb_hx8357d.h`.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `himax,hx8357d` or module aliases.

## Risks
The display descriptor declares gamma metadata but no custom `set_gamma` callback in this file. Initialization relies on HX8357D-specific command constants from the header.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the HX8357D LCD hardware.
