# Research: sources/linux/drivers/power/reset/Makefile

## Purpose
Maps reset and poweroff Kconfig symbols to the concrete object files in `drivers/power/reset`.

## Important APIs/Data Structures
Each `obj-$(CONFIG_...) += ...o` line is the important API for Kbuild. Examples include `POWER_RESET_AT91_RESET` to `at91-reset.o`, `POWER_RESET_GPIO` to `gpio-poweroff.o`, `REBOOT_MODE` to `reboot-mode.o`, `SYSCON_REBOOT_MODE` to `syscon-reboot-mode.o`, and `POWER_RESET_QEMU_VIRT_CTRL` to `qemu-virt-ctrl.o`.

## Control Flow
Kbuild expands the enabled config symbols and compiles or links only the selected objects. Built-in `bool` drivers become built-in objects, and `tristate` symbols can produce modules where allowed.

## Dependencies
The file depends on the reset Kconfig symbols and on the presence of the listed C sources in the same directory.

## Integration Points
It is the build integration point between `drivers/power/Makefile` and each reset implementation. It also exposes helper libraries such as `reboot-mode.o` only when selected.

## Risks
A stale object mapping causes link failures or silently omits a configured driver. Because some filenames differ from symbol names, such as `POWER_MLXBF` building `pwr-mlxbf.o`, review must check both Kconfig and Makefile together.

## Test/Build Signals
Build tests should enable every reset Kconfig symbol at least under `COMPILE_TEST` where possible and verify that the corresponding object appears in verbose build output without missing-source or unresolved-symbol errors.
