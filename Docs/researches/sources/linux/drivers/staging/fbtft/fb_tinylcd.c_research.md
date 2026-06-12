# Research: sources/linux/drivers/staging/fbtft/fb_tinylcd.c

## Purpose
Registers fbtft framebuffer support for the tinylcd.com display display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_tinylcd`, display geometry `320x480`, compatible string `neosec,tinylcd`, and a `struct fbtft_display` containing `init_display` and `set_var` callbacks.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for tinylcd.com display.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `neosec,tinylcd` or module aliases.

## Risks
This is a custom board/display profile rather than a generic controller binding. Fixed dimensions and command values must match the tinylcd.com hardware.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the tinylcd.com display hardware.
