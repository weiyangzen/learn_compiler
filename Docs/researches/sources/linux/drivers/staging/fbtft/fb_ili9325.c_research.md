# Research: sources/linux/drivers/staging/fbtft/fb_ili9325.c

## Purpose
Registers fbtft framebuffer support for the ILI9325 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ili9325`, display geometry `240x320`, compatible string `ilitek,ili9325`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, `set_var`, and `set_gamma` callbacks. Module parameters `bt`, `vc`, `vrh`, `vdv`, and `vcm` tune power/VCOM values.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for ILI9325 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `ilitek,ili9325` or module aliases.

## Risks
Power parameter changes can produce unstable or damaging panel drive levels if set incorrectly. Rotation uses direct GRAM coordinate transforms.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the ILI9325 LCD hardware.
