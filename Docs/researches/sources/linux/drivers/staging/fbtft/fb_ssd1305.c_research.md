# Research: sources/linux/drivers/staging/fbtft/fb_ssd1305.c

## Purpose
Registers fbtft framebuffer support for the SSD1305 OLED display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ssd1305`, display geometry `128x64`, compatible string `solomon,ssd1305`, and a `struct fbtft_display` containing custom `write_vmem`, `init_display`, `set_addr_win`, `blank`, and contrast `set_gamma` callbacks. The code documents that `write_reg()` arguments are sent as independent commands for this controller.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for SSD1305 OLED.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `solomon,ssd1305` or module aliases.

## Risks
Framebuffer writes are monochrome page-oriented. Height-dependent init branches must match actual panel geometry.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the SSD1305 OLED hardware.
