# Research: sources/linux/drivers/nvmem/layouts/Makefile

## Purpose
This Makefile maps NVMEM layout Kconfig symbols to layout parser objects.

## Important APIs/data structures
The file uses three `obj-$(CONFIG_...)` rules: `sl28vpd.o`, `onie-tlv.o`, and `u-boot-env.o`.

## Control flow
During kbuild, enabled layout symbols append their corresponding object to the layouts directory build. Built-in versus module selection follows the tristate value.

## Dependencies
It depends on `drivers/nvmem/layouts/Kconfig` symbols and the named C sources. It is reached because the parent `drivers/nvmem/Makefile` always descends into `layouts/`.

## Integration points
The built objects register `nvmem_layout_driver` instances that bind to devices created by `layouts.c`.

## Risks
The file is small; the main risk is forgetting to add a new layout object when adding a Kconfig symbol, or leaving an object rule for a removed source file.

## Test/build signals
Build signals are successful `make drivers/nvmem/layouts/` with each layout symbol set to `y` or `m`, and expected module/object generation.
