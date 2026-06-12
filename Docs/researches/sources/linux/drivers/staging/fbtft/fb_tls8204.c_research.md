# Research: sources/linux/drivers/staging/fbtft/fb_tls8204.c

## Purpose
Registers fbtft framebuffer support for the TLS8204 LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_tls8204`, display geometry `84x48`, compatible string `teralane,tls8204`, and a `struct fbtft_display` containing `init_display`, `set_addr_win`, custom page-oriented `write_vmem`, and contrast `set_gamma` callbacks. Module parameter `bs` tunes bias voltage level.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for TLS8204 LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `teralane,tls8204` or module aliases.

## Risks
Like PCD8544-style displays, gamma acts as contrast and memory is page-oriented monochrome. Bias misconfiguration can make the display unreadable.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the TLS8204 LCD hardware.
