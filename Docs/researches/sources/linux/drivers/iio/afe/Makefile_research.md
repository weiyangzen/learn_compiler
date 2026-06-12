# Research: sources/linux/drivers/iio/afe/Makefile

## Purpose

This Makefile connects the Analog Front Ends Kconfig symbol to the local IIO rescale driver object.

## Important APIs/Data Structures

- `obj-$(CONFIG_IIO_RESCALE) += iio-rescale.o` is the sole build rule.

## Control Flow

Kbuild includes `iio-rescale.o` when `CONFIG_IIO_RESCALE` is `y` or `m`, and omits it when the symbol is unset. The file contains no custom targets or composite objects.

## Dependencies

The rule depends on `CONFIG_IIO_RESCALE` from `drivers/iio/afe/Kconfig` and on the parent IIO build system descending into this directory.

## Integration Points

It is the build bridge for `sources/linux/drivers/iio/afe/iio-rescale.c`, allowing that platform driver to be built as either built-in code or a module named `iio-rescale`.

## Risks

With only one object, the main risk is symbol drift: renaming the Kconfig symbol or C file without updating this rule would disable the driver build. New AFE drivers should preserve alphabetical order as requested by the comment.

## Test/Build Signals

Build signals are visible object/module generation for `iio-rescale.o` when `CONFIG_IIO_RESCALE` is enabled and no local build output when disabled.
