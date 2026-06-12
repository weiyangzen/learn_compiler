# Research: sources/linux/drivers/iio/addac/Makefile

## Purpose

This Makefile maps ADDAC Kconfig symbols to the driver objects built by kbuild.

## Important APIs/Data Structures

- `obj-$(CONFIG_AD74115) += ad74115.o`
- `obj-$(CONFIG_AD74413R) += ad74413r.o`
- `obj-$(CONFIG_STX104) += stx104.o`

## Control Flow

Kbuild evaluates each `obj-$(CONFIG_...)` expression after configuration. A value of `y` links the object into the built-in kernel object for the directory; a value of `m` builds a loadable module; an unset symbol omits the object.

## Dependencies

This file depends on symbols declared in `drivers/iio/addac/Kconfig`. The individual C files depend on the subsystems selected there, including SPI/regmap/IIO buffer support for ADI devices and ISA/regmap/GPIO/I8254 support for STX104.

## Integration Points

It is included from the parent IIO build hierarchy and is the only local bridge between configuration and compilation for `ad74115.c`, `ad74413r.c`, and `stx104.c`.

## Risks

Symbol/object mismatches would silently prevent a configured driver from building or try to build the wrong target. The directory convention asks entries to stay alphabetized, so new drivers should be added consistently with Kconfig.

## Test/Build Signals

Build signals are the presence of `ad74115.o`, `ad74413r.o`, or `stx104.o` in the build output when the matching config is enabled, and absence when disabled.
