# Research: sources/linux/drivers/staging/fbtft/fb_hx8347d.c

## Purpose
Registers fbtft framebuffer support for the HX8347D LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_hx8347d`, display geometry `320x240`, compatible string `himax,hx8347d`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, `set_var`, and `set_gamma` callbacks.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for HX8347D LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `himax,hx8347d` or module aliases.

## Risks
Landscape-native dimensions and rotation-specific address mode handling are easy to mismatch with panel mounting. Default gamma is all zeros, so panel tuning may be required.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the HX8347D LCD hardware.
