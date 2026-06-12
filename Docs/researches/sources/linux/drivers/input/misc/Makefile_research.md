# Research: sources/linux/drivers/input/misc/Makefile

## Purpose

This file maps miscellaneous input Kconfig symbols to kernel objects. For this work item, it connects PMIC onkey and AD714x bus options to their compiled object files.

## Important APIs/Data Structures

- `obj-$(CONFIG_INPUT_88PM860X_ONKEY) += 88pm860x_onkey.o`
- `obj-$(CONFIG_INPUT_88PM80X_ONKEY) += 88pm80x_onkey.o`
- `obj-$(CONFIG_INPUT_88PM886_ONKEY) += 88pm886-onkey.o`
- `obj-$(CONFIG_INPUT_AB8500_PONKEY) += ab8500-ponkey.o`
- `obj-$(CONFIG_INPUT_AD714X) += ad714x.o`
- `obj-$(CONFIG_INPUT_AD714X_I2C) += ad714x-i2c.o`
- `obj-$(CONFIG_INPUT_AD714X_SPI) += ad714x-spi.o`

## Control Flow

The kernel build system expands each `obj-y` or `obj-m` assignment based on the resolved Kconfig symbol. Core AD714x support and its I2C/SPI bus glue are separate entries, so a functional AD714x build needs the shared core plus at least one bus object.

## Dependencies

This file depends on Kbuild conventions and symbols defined in the adjacent Kconfig. It does not encode dependencies itself; it assumes Kconfig has already selected valid combinations.

## Integration Points

The object list is the build-time bridge between configuration and the C sources under `drivers/input/misc`. It determines module names documented in Kconfig help and used by module autoloading.

## Risks

Symbol/object mismatches cause selected drivers not to build or wrong module names. The AD714x split requires the core object to be present with bus glue; selecting only bus glue would fail if Kconfig did not enforce the dependency.

## Test/Build Signals

Signals include `make drivers/input/misc/` compiling the expected objects for enabled symbols, module outputs matching Kconfig help, and no unresolved AD714x core symbols when I2C or SPI bus glue is enabled.
