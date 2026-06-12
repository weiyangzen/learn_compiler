# Research: sources/linux/drivers/staging/fbtft/fb_s6d02a1.c

## Purpose
Registers fbtft framebuffer support for the S6D02A1 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_s6d02a1`, display geometry `128x160`, compatible string `samsung,s6d02a1`, and a `struct fbtft_display` containing a long default init sequence and `set_var` callback. The initialization sequence includes password/unlock, power, gamma, tear, pixel-format, and display-on commands.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for S6D02A1 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `samsung,s6d02a1` or module aliases.

## Risks
Long delay-heavy initialization is panel-specific. Incorrect MADCTL color/order bits can show mirrored or swapped-color output.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the S6D02A1 LCD hardware.
