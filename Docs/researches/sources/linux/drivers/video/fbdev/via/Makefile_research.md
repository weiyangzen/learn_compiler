# Research: sources/linux/drivers/video/fbdev/via/Makefile

## Purpose
This Makefile defines the object composition for the VIA framebuffer driver. When `CONFIG_FB_VIA` is enabled, it builds one composite `viafb.o` from the core fbdev file and numerous hardware, output, I2C, acceleration, mode, and auxiliary transmitter modules.

## Important APIs/data structures
The main Kbuild target is `obj-$(CONFIG_FB_VIA) += viafb.o`. `viafb-y` lists the object files linked into the driver, including `viafbdev.o`, `hw.o`, `via_i2c.o`, `dvi.o`, `lcd.o`, `ioctl.o`, `accel.o`, `global.o`, mode tables, core/gpio/modesetting/clock files, and auxiliary EDID/transmitter helpers.

## Control flow
Kbuild includes this directory target only when the parent Makefile descends into fbdev and `CONFIG_FB_VIA` selects the object. The listed `viafb-y` objects are linked together in order into the composite driver object.

## Dependencies
The Makefile depends on the `CONFIG_FB_VIA` Kconfig symbol and the presence of all listed source files in the VIA fbdev directory. The object list reflects internal dependencies among global state, chip/output identification, register programming, I2C, LCD/DVI transmitters, acceleration, and mode tables.

## Integration points
This file is the build integration point for `accel.c`, `dvi.c`, `global.c`, `hw.c`, and the wider VIA fbdev implementation. It ensures these helpers are not independent modules but one linked driver with shared globals and cross-file function calls.

## Risks
Because the driver is built as one composite object, missing or renamed source files break the whole `CONFIG_FB_VIA` build. The Makefile does not provide per-feature object guards for DVI/LCD/aux helpers, so compile-time configuration must be handled inside source files or Kconfig dependencies.

## Test/build signals
Build with `CONFIG_FB_VIA=y` and `CONFIG_FB_VIA=m`. Expected output is a single `viafb.o` containing all `viafb-y` objects with no unresolved references among hardware, DVI, LCD, acceleration, and aux helpers.
