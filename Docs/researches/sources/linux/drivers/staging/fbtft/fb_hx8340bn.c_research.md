# Research: sources/linux/drivers/staging/fbtft/fb_hx8340bn.c

## Purpose
Registers fbtft framebuffer support for the HX8340BN LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_hx8340bn`, display geometry `176x220`, compatible string `himax,hx8340bn`, and a `struct fbtft_display` containing `init_display`, `set_var`, and `set_gamma` callbacks with two 15-entry gamma curves. Module parameter `emulate` can force 9-bit emulation behavior.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for HX8340BN LCD.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `himax,hx8340bn` or module aliases.

## Risks
Gamma register packing validates curve values but remains controller-specific. The optional emulation mode can change bus semantics and must match SPI wiring.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the HX8340BN LCD hardware.
