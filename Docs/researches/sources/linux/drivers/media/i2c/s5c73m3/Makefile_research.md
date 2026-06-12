# Research: sources/linux/drivers/media/i2c/s5c73m3/Makefile

## Purpose

This Makefile defines how the Samsung S5C73M3 camera driver is built from its split implementation files. It creates one composite object, `s5c73m3.o`, from the core, SPI transport, and controls objects when `CONFIG_VIDEO_S5C73M3` is enabled.

## Important APIs/data structures

- `s5c73m3-objs` lists the object files linked into the driver module or built-in object: `s5c73m3-core.o`, `s5c73m3-spi.o`, and `s5c73m3-ctrls.o`.
- `obj-$(CONFIG_VIDEO_S5C73M3)` connects the composite driver to the kernel build system.

## Control flow

There is no runtime control flow. At build time, kbuild expands the `s5c73m3-objs` composite list and links the three implementation units into `s5c73m3.o` only when the S5C73M3 Kconfig symbol is selected.

## Dependencies

The build definition depends on the surrounding kernel kbuild infrastructure and on a Kconfig symbol named `CONFIG_VIDEO_S5C73M3`. The listed object files must share declarations through `s5c73m3.h`, with exported non-static functions from core, SPI, and controls resolving at link time.

## Integration points

The Makefile is the integration point between the media I2C build directory and the S5C73M3 split driver. It ensures that the I2C-facing core, SPI firmware-loader helper, and V4L2 control implementation are packaged as one driver.

## Risks

- Any missing object in `s5c73m3-objs` would surface as unresolved symbols for functions declared in `s5c73m3.h`.
- The Makefile does not express conditional SPI or control support; all three objects are always part of the driver when `CONFIG_VIDEO_S5C73M3` is enabled.
- Build failures in any one listed C file block the composite object.

## Test/build signals

The primary signal is successful kbuild linkage of `s5c73m3.o` with `CONFIG_VIDEO_S5C73M3=y` or `m`. A useful focused check is `make drivers/media/i2c/s5c73m3/` in a configured kernel tree, followed by symbol inspection to confirm the composite includes the core I2C driver, SPI helper, and controls code.
