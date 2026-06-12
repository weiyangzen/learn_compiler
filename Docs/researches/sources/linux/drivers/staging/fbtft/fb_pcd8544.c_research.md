# Research: sources/linux/drivers/staging/fbtft/fb_pcd8544.c

## Purpose
Registers fbtft framebuffer support for the PCD8544 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_pcd8544`, display geometry `84x48`, compatible string `philips,pcd8544`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, custom monochrome `write_vmem`, and `set_gamma` contrast callback. Module parameters `tc` and `bs` tune temperature coefficient and bias level.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for PCD8544 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `philips,pcd8544` or module aliases.

## Risks
Gamma is used as contrast, not color gamma. The memory layout is page-oriented monochrome, so framebuffer conversion must match controller page addressing.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the PCD8544 LCD hardware.
