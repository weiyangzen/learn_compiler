# Research: sources/linux/drivers/media/i2c/et8ek8/Makefile

## Purpose
This Makefile defines how the ET8EK8 sensor driver is built from its mode-table object and main driver object when `CONFIG_VIDEO_ET8EK8` is enabled.

## Important APIs/Data Structures
- `et8ek8-objs += et8ek8_mode.o et8ek8_driver.o` declares the composite object parts.
- `obj-$(CONFIG_VIDEO_ET8EK8) += et8ek8.o` links the composite object into the kernel or module build based on the Kconfig symbol.

## Control Flow
There is no runtime flow. Kbuild expands `obj-$(CONFIG_VIDEO_ET8EK8)` during compilation. If the symbol is `y`, `et8ek8.o` is linked into the built-in kernel objects; if `m`, it becomes a module; if unset, neither source object is compiled through this rule.

## Dependencies
- Depends on Kbuild composite-object semantics.
- Depends on `VIDEO_ET8EK8` from the adjacent Kconfig file.
- Depends on `et8ek8_mode.c` and `et8ek8_driver.c` being present and providing compatible symbols, especially the `meta_reglist` mode data consumed by the driver.

## Integration Points
- Connects the static mode/register-list data object with the operational I2C V4L2 driver.
- Provides the build artifact that contains the OF/I2C module tables from `et8ek8_driver.c`.
- Participates in the larger media I2C Makefile tree through the parent directory.

## Risks
- Omitting either object breaks the driver: `et8ek8_driver.o` supplies probe/control/runtime logic, while `et8ek8_mode.o` supplies register lists.
- Object order is simple but meaningful for review because both objects are merged into a single module namespace.
- Any rename of the Kconfig symbol, object stem, or source files must be coordinated across this Makefile and the driver.

## Test/Build Signals
- `CONFIG_VIDEO_ET8EK8=y` should compile and link `et8ek8.o` into the kernel image.
- `CONFIG_VIDEO_ET8EK8=m` should create the ET8EK8 module from both object files.
- Undefined references to mode data or missing object errors indicate the Makefile no longer matches the source layout.
