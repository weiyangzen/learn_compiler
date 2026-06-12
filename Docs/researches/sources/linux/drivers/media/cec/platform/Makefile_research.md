# Research: sources/linux/drivers/media/cec/platform/Makefile

## Purpose
This Makefile maps platform CEC Kconfig symbols to platform driver subdirectories.

## Important APIs/Data Structures
It conditionally includes `cros-ec/`, `cec-gpio/`, `s5p/`, `seco/`, `sti/`, `stm32/`, and `tegra/`, while always descending into `meson/` so Meson child objects can be gated locally.

## Control Flow
kbuild visits this directory from the CEC parent Makefile. Driver subdirectories are added according to `CONFIG_CEC_*` symbols; Meson is always visited to let its child Makefile select `ao-cec.o` or `ao-cec-g12a.o`.

## Dependencies
The file depends on symbols from `drivers/media/cec/platform/Kconfig` and on child Makefiles providing object-level gates.

## Integration Points
It bridges platform CEC Kconfig entries to implementation directories for ChromeOS EC, GPIO, Meson, Samsung S5P, SECO, STi, STM32, and Tegra drivers.

## Risks
The comment requests alphabetic order; adding new directories out of order increases maintenance friction. Always visiting `meson/` means Meson’s child Makefile must keep all objects correctly gated.

## Test/Build Signals
Selecting each platform CEC symbol should cause kbuild to enter and compile that driver’s child directory. With no platform CEC symbols enabled, the always-entered Meson directory should still compile no objects unless its symbols are selected.
