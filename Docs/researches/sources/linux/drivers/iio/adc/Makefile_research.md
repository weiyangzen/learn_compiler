# Research: sources/linux/drivers/iio/adc/Makefile

## Purpose

This Makefile maps IIO ADC Kconfig symbols to the object files that are compiled into the kernel or modules. In this subset it provides the build linkage for the 88PM886, AB8500, and AD4000 ADC drivers.

## Important APIs/Data Structures

- `obj-$(CONFIG_IIO_ADC_HELPER) += industrialio-adc.o` builds the generic ADC helper.
- `obj-$(CONFIG_88PM886_GPADC) += 88pm886-gpadc.o` links the Marvell PMIC GPADC driver.
- `obj-$(CONFIG_AB8500_GPADC) += ab8500-gpadc.o` links the ST-Ericsson AB8500 GPADC driver.
- `obj-$(CONFIG_AD4000) += ad4000.o` links the Analog Devices AD4000-family SPI ADC driver.
- Composite-object syntax is used for `xilinx-xadc-y`, showing the file also handles multi-object drivers.

## Control Flow

- Kbuild expands each `obj-$(CONFIG_...)` assignment based on the final `.config`.
- Built-in symbols add objects to the built-in ADC directory; module symbols produce loadable modules where the Kconfig option is tristate.
- The file is ordered alphabetically by driver symbol, matching the maintenance note near the top.

## Dependencies

- Consumes Kconfig symbols defined in the local ADC `Kconfig` and elsewhere.
- Depends on Kbuild's standard `obj-y` and `obj-m` expansion behavior.
- Source files referenced here must exist in the same directory or provide declared composite object parts.

## Integration Points

- This file is the final build bridge from configuration to compiled ADC drivers.
- The Kconfig reports for this subset explain when `CONFIG_88PM886_GPADC`, `CONFIG_AB8500_GPADC`, and `CONFIG_AD4000` are available; this file turns those selections into object builds.
- Module names documented in Kconfig generally follow the object names listed here.

## Risks

- A missing or incorrect object mapping makes a selectable Kconfig driver produce no compiled code.
- Renaming source files requires synchronized Makefile updates.
- Alphabetical ordering is a convention that reduces conflicts; violating it can make future additions harder to review.
- Composite drivers need complete object component lists, or link-time failures can appear only under specific configs.

## Test/Build Signals

- Build signal: with `CONFIG_88PM886_GPADC=m`, Kbuild emits `88pm886-gpadc.ko`; with `CONFIG_AD4000=m`, it emits `ad4000.ko`.
- Built-in signal: bool or `=y` ADC symbols add their objects to the built-in ADC directory.
- Regression signal: `No rule to make target` or unresolved object references usually indicate Makefile/source-name drift.
