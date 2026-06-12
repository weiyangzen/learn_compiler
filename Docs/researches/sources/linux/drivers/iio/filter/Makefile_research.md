# Research: sources/linux/drivers/iio/filter/Makefile

## Purpose
This Makefile builds IIO filter drivers. In the listed scope it maps `CONFIG_ADMV8818` to the ADMV8818 driver object.

## Important APIs and Data Structures
The only object rule is `obj-$(CONFIG_ADMV8818) += admv8818.o`.

## Control Flow
Kbuild includes `admv8818.o` when the Kconfig symbol is built-in or module and omits it otherwise.

## Dependencies
The file depends on Kbuild and the `ADMV8818` Kconfig symbol.

## Integration Points
It connects the Kconfig menu entry to compilation of `sources/linux/drivers/iio/filter/admv8818.c`.

## Risks
The file requires alphabetical order for new entries, but the current single entry has no ordering complexity.

## Test/Build Signals
Setting `CONFIG_ADMV8818=y` or `m` should compile `admv8818.o`. Disabling it should produce no filter object from this directory.
