# Research: sources/linux/drivers/iio/potentiostat/Makefile

## Purpose
Maps potentiostat Kconfig options to object files.

## Important APIs/Data Structures
The sole rule is `obj-$(CONFIG_LMP91000) += lmp91000.o`.

## Control Flow
No runtime flow. Kbuild includes the LMP91000 object when the symbol is enabled.

## Dependencies
Depends on `CONFIG_LMP91000` from the adjacent Kconfig file.

## Integration Points
Connects the LMP91000 potentiostat implementation to kernel/module builds, though the source file itself is outside this work item.

## Risks
If additional potentiostat drivers are added, Kconfig and Makefile must stay synchronized and ordered.

## Test/Build Signals
With `CONFIG_LMP91000=y` or `m`, build output should include `lmp91000.o` or `lmp91000.ko`.
