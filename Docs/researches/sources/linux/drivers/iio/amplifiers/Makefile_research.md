# Research: sources/linux/drivers/iio/amplifiers/Makefile

## Purpose

This Makefile maps amplifier-related IIO Kconfig symbols to their corresponding driver objects.

## Important APIs/Data Structures

- `obj-$(CONFIG_AD8366) += ad8366.o`
- `obj-$(CONFIG_ADA4250) += ada4250.o`
- `obj-$(CONFIG_ADL8113) += adl8113.o`
- `obj-$(CONFIG_HMC425) += hmc425a.o`

## Control Flow

Kbuild expands each object rule based on the configured symbol value. Enabled built-in symbols compile into the kernel image path, enabled module symbols build loadable modules, and disabled symbols produce no object.

## Dependencies

The symbols are declared in `drivers/iio/amplifiers/Kconfig`. The individual objects rely on dependencies selected or required there, such as SPI, GPIOLIB, REGMAP_SPI, and BITREVERSE.

## Integration Points

This file is included by the parent IIO build hierarchy and is the local bridge from configuration to compilation for amplifier drivers, including `ad8366.c`.

## Risks

Object names must match source filenames and module expectations. A mismatch between this Makefile and Kconfig would make a visible configuration option ineffective or attempt to build the wrong source.

## Test/Build Signals

Build signals are the expected `.o` files or modules appearing for enabled symbols and no amplifier object generated for disabled symbols.
