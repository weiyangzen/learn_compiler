# Research: sources/linux/drivers/power/reset/Kconfig

## Purpose
Defines the board-level reset and poweroff driver menu and all per-platform reset, reboot-mode, and poweroff configuration symbols covered by this directory.

## Important APIs/Data Structures
The central symbol is `POWER_RESET`, a boolean menu gate. Per-driver symbols include platform-specific options such as `POWER_RESET_AS3722`, `POWER_RESET_AT91_RESET`, `POWER_RESET_GPIO`, `POWER_RESET_SYSCON`, `REBOOT_MODE`, `SYSCON_REBOOT_MODE`, `NVMEM_REBOOT_MODE`, `POWER_MLXBF`, and `POWER_RESET_QEMU_VIRT_CTRL`. The data carried here is dependency, default, `select`, and tristate/bool metadata.

## Control Flow
When `POWER_RESET` is enabled, Kconfig exposes the individual reset and poweroff drivers. Each option constrains selection by architecture, firmware interface, bus, or helper subsystem, and some options select helper libraries such as `MFD_SYSCON`, `REBOOT_MODE`, `AUXILIARY_BUS`, or `REGMAP_I2C`.

## Dependencies
The file depends on architecture symbols (`ARCH_AT91`, `ARCH_QCOM`, `ARM`, `ARM64`, and others), subsystem symbols for MFD, OF, PCI, I2C, regulators, syscon, and compile-test support.

## Integration Points
Its symbols are consumed by `drivers/power/reset/Makefile`, which maps each enabled option to a reset-directory object. The `REBOOT_MODE` helper is selected by concrete reboot-mode providers and exports APIs used by `qcom-pon`, `syscon-reboot-mode`, and `nvmem-reboot-mode`.

## Risks
Incorrect dependencies can expose drivers on platforms without required APIs or hide them from compile-test coverage. Because several drivers use global restart or poweroff hooks, accidental multi-driver enablement may still compile but produce runtime priority or ownership conflicts.

## Test/Build Signals
Build signals include Kconfig parse success, `allmodconfig`/`allyesconfig` coverage for tristate options, architecture-specific default selection, and matching object inclusion in the reset Makefile for every visible symbol.
