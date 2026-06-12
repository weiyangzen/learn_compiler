# Research: sources/linux/drivers/staging/fbtft/fb_ssd1351.c

## Purpose
Registers fbtft framebuffer support for the SSD1351 color OLED display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_ssd1351`, display geometry `128x128`, compatible string `solomon,ssd1351`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, `set_var`, `set_gamma`, `blank`, and onboard-backlight registration callbacks. Implements a backlight device update path for onboard brightness control.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for SSD1351 color OLED.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `solomon,ssd1351` or module aliases.

## Risks
The onboard backlight path adds state outside normal framebuffer writes and must be registered against valid fbtft state. Gamma has 63 values and rotation changes remap commands.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the SSD1351 color OLED hardware.
