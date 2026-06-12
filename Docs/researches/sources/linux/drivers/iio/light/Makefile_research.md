# Research: sources/linux/drivers/iio/light/Makefile

## Purpose
This Makefile maps IIO light sensor Kconfig symbols to the object files that implement the corresponding drivers.

## Important APIs/data structures
- `obj-$(CONFIG_ACPI_ALS) += acpi-als.o` and similar assignments conditionally include driver objects.
- The work-item objects are `acpi-als.o`, `adjd_s311.o`, `adux1020.o`, `al3000a.o`, `al3010.o`, `al3320a.o`, `apds9160.o`, `apds9300.o`, `apds9306.o`, `apds9960.o`, and `as73211.o`.
- Some source names intentionally differ from config symbols, such as `CONFIG_AS73211` building `as73211.o`.

## Control flow
There is no runtime control flow. Kbuild expands each `obj-y` or `obj-m` assignment according to the resolved Kconfig value and compiles the selected objects into the built-in driver tree or into loadable modules.

## Dependencies
The file depends on Kbuild and the config symbols declared in `sources/linux/drivers/iio/light/Kconfig`. It assumes that every referenced `.o` has a matching source file in the same directory or a composite object definition elsewhere.

## Integration points
This file is the build integration point between Kconfig selections and the source files in `drivers/iio/light`. It also participates in module naming, because single-object module names generally follow the object stem.

## Risks
If a Kconfig symbol is added without a matching Makefile line, the driver can be configured but will not build. If an object is listed under the wrong symbol, the wrong driver can be compiled or helper dependencies may be missing. Alphabetical ordering is requested by the file comment, and drift increases merge-conflict risk.

## Test/build signals
Useful signals are successful `make M=drivers/iio/light` builds for enabled symbols, module output matching help-text module names, and no orphaned config symbols or object references when comparing this file with `Kconfig`.
