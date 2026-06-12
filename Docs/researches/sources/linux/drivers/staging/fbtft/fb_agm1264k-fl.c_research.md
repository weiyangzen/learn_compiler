# Research: sources/linux/drivers/staging/fbtft/fb_agm1264k-fl.c

## Purpose
Registers fbtft framebuffer support for the AGM1264K-FL dual KS0108-compatible LCD display controller. It supplies the controller initialization data and callback table needed by the shared fbtft core.

## Important APIs/Data Structures
Defines driver name `fb_agm1264k-fl`, display geometry `128x64`, compatible string `displaytronic,fb_agm1264k-fl`, and a `struct fbtft_display` containing `verify_gpios`, custom `write_register`, address-window, VMEM, low-level write, and init callbacks. It uses auxiliary GPIOs for chip-select/RW control and dithers framebuffer pixels into monochrome output.

## Control Flow
At module registration, the fbtft macro binds the compatible/module aliases to the display descriptor. During probe, fbtft allocates framebuffer state, calls the initialization sequence or `init_display()` when present, then uses address-window, rotation, gamma, blanking, and VMEM callbacks from this file as screen updates occur. Updates split the 128x64 logical display across two 64x64 controller halves and run ordered/error-diffusion style conversion before writes.

## Dependencies
Depends on the staging fbtft core, Linux module/SPI/platform registration support, and the controller command set for AGM1264K-FL dual KS0108-compatible LCD. Requires GPIO lines for WR/DC/RW/CS0/CS1 and an 8-bit style write path.

## Integration Points
Built through `drivers/staging/fbtft/Makefile` under the matching `CONFIG_FB_TFT_*` symbol and selected from `fbtft/Kconfig`. It integrates with userspace through the framebuffer device exported by fbtft and with firmware/platform data through `displaytronic,fb_agm1264k-fl` or module aliases.

## Risks
GPIO validation is central; missing auxiliary GPIOs break operation. The pixel diffusion and two-chip addressing make off-by-one and orientation errors more likely than in simple RGB panels.

## Test/Build Signals
No local build was run. Build with the matching fbtft Kconfig option enabled and verify probe logs, framebuffer creation, rotation handling, and visible panel updates for the AGM1264K-FL dual KS0108-compatible LCD hardware.
