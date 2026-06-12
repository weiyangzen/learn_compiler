# Research: sources/linux/drivers/power/supply/Kconfig

## Purpose

This Kconfig file defines the power-supply subsystem menu, core options, and per-driver configuration symbols. For the listed drivers, it controls whether the 88PM860x battery/charger pair and AB8500 battery-management stack are selectable and what dependencies must be satisfied.

## Important APIs/Data Structures

- `menuconfig POWER_SUPPLY` gates the whole power-supply class.
- `POWER_SUPPLY_DEBUG` enables debug messages through `subdir-ccflags` in the Makefile.
- `POWER_SUPPLY_HWMON` selects optional hwmon exposure when hwmon support is available.
- `BATTERY_88PM860X` is a tristate battery monitor option depending on `MFD_88PM860X`.
- `CHARGER_88PM860X` is a tristate charger option depending on both `MFD_88PM860X` and `BATTERY_88PM860X`.
- `AB8500_BM` is a bool option depending on `AB8500_CORE`, `AB8500_GPADC`, built-in IIO, and OF, and selecting thermal framework support.

## Control Flow

Kconfig control flow is declarative. `POWER_SUPPLY` enables the enclosing menu; all driver symbols inside it become visible only when the subsystem is enabled. Selecting `BATTERY_88PM860X` makes the battery monitor buildable. Selecting `CHARGER_88PM860X` requires the battery monitor, enforcing the charger driver's runtime lookup of `battery-monitor`. Selecting `AB8500_BM` builds the AB8500 battery-management set as built-in-only because it is `bool` and because its IIO dependency requires `IIO = y`.

## Dependencies

The file expresses dependencies on subsystem symbols such as `I2C`, `IIO`, `MFD_*`, `OF`, `THERMAL`, `HWMON`, and platform-specific PMIC cores. The listed 88PM860x options depend on the PM860x MFD core, while AB8500 battery management depends on AB8500 core, AB8500 GPADC, OF, and built-in IIO.

## Integration Points

The selected symbols are consumed by `drivers/power/supply/Makefile` to include object files. The `CHARGER_88PM860X` dependency mirrors the source-level power-supply name coupling to `battery-monitor`. `AB8500_BM` selects thermal support used by the AB8500 battery temperature driver and builds the shared AB8500 battery-management object set.

## Risks

The AB8500 stack is all-or-nothing under a single bool, so individual AB8500 subdrivers cannot be enabled independently through this file. `CHARGER_88PM860X` depends on `BATTERY_88PM860X`, but that does not guarantee probe order at runtime. Many options have hardware-specific dependencies, so compile-test coverage for older PMIC drivers may be limited unless the dependency graph permits it.

## Test/Build Signals

Expected configuration-to-build signals are `CONFIG_BATTERY_88PM860X` producing `88pm860x_battery.o`, `CONFIG_CHARGER_88PM860X` producing `88pm860x_charger.o`, and `CONFIG_AB8500_BM` producing the AB8500 battery-management object group. Menu visibility and dependency checks can be validated with kernel configuration tools, while compile validation depends on enabling `POWER_SUPPLY` plus each target symbol's dependencies.
