# Research: sources/linux/drivers/iio/afe/Kconfig

## Purpose

This Kconfig file defines the Analog Front Ends IIO submenu and the `IIO_RESCALE` option.

## Important APIs/Data Structures

- `menu "Analog Front Ends"` groups AFE options.
- `config IIO_RESCALE` controls compilation of the generic IIO rescale platform driver.
- Help text describes supported rescaling use cases: voltage dividers, current sense shunts, and current sense amplifiers.

## Control Flow

Kconfig evaluates this symbol during kernel configuration. When `IIO_RESCALE` is enabled as built-in or module, kbuild includes `iio-rescale.o` through the AFE Makefile. There are no explicit dependency or select clauses in this file.

## Dependencies

Dependencies are implicit in the C implementation and broader IIO build context: platform devices, firmware properties, IIO consumers, and the IIO core.

## Integration Points

The symbol maps to `obj-$(CONFIG_IIO_RESCALE)` in `drivers/iio/afe/Makefile`. Device tree compatible strings in `iio-rescale.c` provide the runtime binding for the enabled driver.

## Risks

Because no dependencies are declared here, missing lower-level assumptions would appear as compile errors if the surrounding IIO framework did not already provide them. Help text is less complete than the C driver's current compatible table, which also covers temperature rescale variants.

## Test/Build Signals

Build signals are `CONFIG_IIO_RESCALE=y` linking the driver built-in or `CONFIG_IIO_RESCALE=m` producing the `iio-rescale` module. Configuration should expose the option under Industrial I/O Analog Front Ends.
