# Research: sources/linux/drivers/soc/amlogic/Makefile

## Purpose
Maps Amlogic Kconfig symbols to their compiled object files.

## Important APIs/data structures
Uses `obj-$(CONFIG_MESON_CANVAS)`, `obj-$(CONFIG_MESON_CLK_MEASURE)`, `obj-$(CONFIG_MESON_GX_SOCINFO)`, and `obj-$(CONFIG_MESON_MX_SOCINFO)` to select `meson-canvas.o`, `meson-clk-measure.o`, `meson-gx-socinfo.o`, and `meson-mx-socinfo.o`.

## Control flow
kbuild evaluates each object assignment and includes enabled objects in the Amlogic SoC driver build.

## Dependencies
Depends on the symbols defined in the local Kconfig and the listed C source files.

## Integration points
This is the build link between the Amlogic Kconfig menu and the actual driver implementations.

## Risks
Object name drift or missing entries would silently prevent configured drivers from building. Because the file is small, most risk is mechanical.

## Test/build signals
Builds with each `CONFIG_MESON_*` option enabled verify the object mapping.
