# Research: sources/linux/drivers/staging/fbtft/fb_hx8353d.c

## Purpose
Registers fbtft framebuffer support for the HX8353D LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_hx8353d`, display geometry `128x160`, compatible string `himax,hx8353d`, and a `struct fbtft_display` containing `init_display`, `set_var`, and `set_gamma` callbacks with one 19-value gamma curve.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for HX8353D LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `himax,hx8353d` or module aliases.

## Risks
Gamma validation is compact but controller-specific. Address mode changes are limited to rotation/color-order writes, so nonstandard panel offsets are not handled here.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the HX8353D LCD hardware.
