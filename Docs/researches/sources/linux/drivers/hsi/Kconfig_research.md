# Research: sources/linux/drivers/hsi/Kconfig

## Purpose
This Kconfig file introduces the top-level High Speed Synchronous Serial Interface subsystem option. It describes HSI as a synchronous serial interface mainly used between application processors and cellular modems, and it includes controller and client configuration menus when HSI is enabled.

## Important APIs/Data Structures
- `menuconfig HSI` is a tristate build option for the HSI subsystem.
- `config HSI_BOARDINFO` is an internal boolean defaulting to `y` when HSI is enabled.
- `source "drivers/hsi/controllers/Kconfig"` and `source "drivers/hsi/clients/Kconfig"` include subordinate configuration files.

## Control Flow
There is no runtime control flow. At configuration time, enabling `HSI` exposes the controller and client menus and makes `HSI_BOARDINFO` available to build board-info support.

## Dependencies
- This top-level option has no explicit dependency in the file.
- Subordinate HSI controller and client options provide their own dependencies.

## Integration Points
- `drivers/hsi/Makefile` consumes `CONFIG_HSI` and `CONFIG_HSI_BOARDINFO` to build core HSI objects.
- HSI client drivers under `drivers/hsi/clients` depend on `HSI` through their own Kconfig entries.
- HSI controller Kconfig entries are included through this file.

## Risks
- Disabling `HSI` hides all dependent clients and controllers, so modem-related drivers may disappear from builds.
- `HSI_BOARDINFO` defaults on without visible help text here; changes to that default can affect board-data registration paths.

## Test/Build Signals
- Build checks should include `CONFIG_HSI=y`, `CONFIG_HSI=m`, and `CONFIG_HSI=n` to verify core, modular, and disabled dependency behavior.
- Configuration tests should confirm that controller and client menus only appear when `HSI` is enabled.
