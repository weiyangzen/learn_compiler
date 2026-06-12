# Research: sources/linux/drivers/media/i2c/ccs/Makefile

## Purpose
This Makefile defines how the generic MIPI CCS sensor driver is assembled from its component objects and connected to the `CONFIG_VIDEO_CCS` Kconfig symbol.

## Important APIs/data structures
- `ccs-objs` aggregates `ccs-core.o`, `ccs-reg-access.o`, `ccs-quirk.o`, `ccs-limits.o`, and `ccs-data.o` into the composite `ccs.o` object.
- `obj-$(CONFIG_VIDEO_CCS) += ccs.o` builds the composite driver when `VIDEO_CCS` is enabled.
- `ccflags-y += -I $(srctree)/drivers/media/i2c` adds the media I2C directory to the compiler include path.

## Control flow
There is no runtime control flow. Kbuild expands `ccs-objs` into a linked composite object and includes it in the kernel or module build according to the value of `CONFIG_VIDEO_CCS`.

## Dependencies
The file depends on Kbuild composite-object conventions and on the listed source objects existing in the same directory. The include path supports headers located under `drivers/media/i2c`, including shared helpers such as the CCS PLL header.

## Integration points
It connects the `ccs/Kconfig` option to actual compilation. The composite object groups core driver logic, register access, quirks, limits, and static data into one driver module or built-in object.

## Risks
Object-list ordering can matter when initialization data or symbol references are sensitive, although normal Kbuild linking handles typical dependencies. Missing any listed `.c` counterpart or removing the include path can break compilation. This Makefile only covers CCS directory objects; shared helpers such as `ccs-pll.c` are selected and built by higher-level media I2C build rules.

## Test/build signals
Build signals include Kbuild producing `ccs.o` with all five component objects when `CONFIG_VIDEO_CCS` is enabled, and successful inclusion of headers from `drivers/media/i2c`.
