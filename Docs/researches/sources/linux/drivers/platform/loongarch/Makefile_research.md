# Research: sources/linux/drivers/platform/loongarch/Makefile

## Purpose
This Makefile builds LoongArch platform-specific drivers.

## Important APIs/Data Structures
The only object mapping is `obj-$(CONFIG_LOONGSON_LAPTOP) += loongson-laptop.o`.

## Control Flow
Kbuild includes the Loongson laptop ACPI driver when `CONFIG_LOONGSON_LAPTOP` is enabled.

## Dependencies
Dependencies are enforced by `Kconfig`; this file only maps the selected symbol to its object.

## Integration Points
It connects the LoongArch platform driver menu to `loongson-laptop.c`.

## Risks
There is no conditional object complexity. Any missing subsystem dependency would appear during compilation of the driver source.

## Test/Build Signals
Expected output is `loongson-laptop.ko` when configured as a module.
