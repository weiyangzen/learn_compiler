# Research: sources/linux/drivers/soc/loongson/Makefile

## Purpose
This Makefile maps Loongson-2 SoC Kconfig symbols to their driver objects.

## Important APIs and Data Structures
It builds `loongson2_guts.o` for `CONFIG_LOONGSON2_GUTS` and `loongson2_pm.o` for `CONFIG_LOONGSON2_PM`.

## Control Flow
Kbuild includes each object only when the corresponding symbol is enabled.

## Dependencies
The file depends on the sibling Kconfig definitions and the broader Loongson SoC build selection.

## Integration Points
It integrates SoC identification and power-management support for Loongson-2 systems.

## Risks
No composite objects are used, so source files must independently satisfy their symbol dependencies.

## Test and Build Signals
Build with each symbol enabled and disabled should include or omit the expected object.
