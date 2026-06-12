# Research: sources/linux/drivers/media/platform/ti/davinci/Makefile

## Purpose
This Makefile connects DaVinci VPIF Kconfig symbols to the compiled objects for the shared VPIF core, capture driver, and display driver.

## Important APIs/Data Structures
The file has two object rules: `obj-$(CONFIG_VIDEO_DAVINCI_VPIF_DISPLAY) += vpif.o vpif_display.o` and `obj-$(CONFIG_VIDEO_DAVINCI_VPIF_CAPTURE) += vpif.o vpif_capture.o`. There are no C APIs or data structures here.

## Control Flow
Build control is conditional on the two Kconfig symbols. Display builds the shared register-programming core and display frontend. Capture builds the same shared core and capture frontend.

## Dependencies
The Makefile depends on Kconfig selecting the symbols defined in the adjacent `Kconfig`. The C files themselves depend on the V4L2, media, videobuf2, platform-device, and DaVinci VPIF support APIs.

## Integration Points
This is the build integration point for `vpif.c`, `vpif_capture.c`, and `vpif_display.c`. The shared `vpif.o` exports symbols consumed by both frontend drivers.

## Risks
Because `vpif.o` is listed under both feature symbols, simultaneous built-in or modular configurations need the kernel build system to coalesce or handle duplicate object references correctly. Any future split of the shared core must update both object lines.

## Test/Build Signals
Expected signals are `vpif.o` plus exactly the requested frontend object(s) appearing in the build. A module configuration should match the Kconfig help text: shared `vpif.ko` plus `vpif_capture.ko` and/or `vpif_display.ko`.
