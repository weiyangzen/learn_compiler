# Research: sources/linux/drivers/power/supply/Makefile

## Purpose

This Makefile maps power-supply Kconfig symbols to object files and defines the core power-supply object composition. For this work item, it shows how the 88PM860x and AB8500 source files are built into the kernel or modules.

## Important APIs/Data Structures

- `subdir-ccflags-$(CONFIG_POWER_SUPPLY_DEBUG) := -DDEBUG` enables debug compilation for the directory when configured.
- `power_supply-y` contains `power_supply_core.o` and conditionally adds sysfs and LED support.
- `obj-$(CONFIG_POWER_SUPPLY)` builds the core `power_supply.o` aggregate.
- `obj-$(CONFIG_BATTERY_88PM860X)` maps to `88pm860x_battery.o`.
- `obj-$(CONFIG_CHARGER_88PM860X)` maps to `88pm860x_charger.o`.
- `obj-$(CONFIG_AB8500_BM)` maps one symbol to `ab8500_bmdata.o ab8500_charger.o ab8500_fg.o ab8500_btemp.o ab8500_chargalg.o`.

## Control Flow

The build system expands `obj-*` entries according to the final `.config`. If `POWER_SUPPLY` is enabled, the core aggregate is built from its component list. If `BATTERY_88PM860X` or `CHARGER_88PM860X` are enabled, their corresponding single C files are compiled. If `AB8500_BM` is enabled, the shared AB8500 battery-management set is compiled together, including the three AB8500 files in this work item and two related files not researched here.

## Dependencies

This file relies on Kconfig to enforce dependencies before object selection. It also depends on conventional kernel build semantics where `obj-y` links built-in objects and `obj-m` builds modules for tristate symbols. The AB8500 symbol is bool in Kconfig, so its object group is expected to be built-in when enabled.

## Integration Points

The Makefile is the bridge between Kconfig symbols and implementation files. It wires `BATTERY_88PM860X` to the `battery-monitor` implementation, `CHARGER_88PM860X` to the USB charger FSM implementation, and `AB8500_BM` to shared data, charger, fuel-gauge, battery-temperature, and charge-algorithm components.

## Risks

The AB8500 object list is grouped under one symbol, so missing dependencies in any one AB8500 subcomponent affect the whole battery-management build. The Makefile cannot encode runtime ordering assumptions, such as the 88PM860x charger expecting the battery supply to exist. Directory-wide `-DDEBUG` can materially change log volume for all files in the directory.

## Test/Build Signals

A build with `CONFIG_BATTERY_88PM860X=m` should produce `88pm860x_battery.ko`; enabling the charger as a module should produce `88pm860x_charger.ko` if dependencies are met. A build with `CONFIG_AB8500_BM=y` should compile and link the AB8500 object group into the kernel. Enabling `CONFIG_POWER_SUPPLY_DEBUG` should add `-DDEBUG` for this directory's compilation units.
