# Research: sources/linux/drivers/staging/fbtft/fb_ssd1331.c

## Purpose
Registers fbtft framebuffer support for the SSD1331 color OLED display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ssd1331`, display geometry `96x64`, compatible string `solomon,ssd1331`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, custom register writer, gamma, and blank callbacks. Uses a 63-entry gamma table.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for SSD1331 color OLED.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `solomon,ssd1331` or module aliases.

## Risks
The custom register writer handles command/data sequencing differently from generic fbtft helpers. Large gamma tables must fit expected controller limits.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the SSD1331 color OLED hardware.
