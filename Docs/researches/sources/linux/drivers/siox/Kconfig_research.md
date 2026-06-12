# Research: sources/linux/drivers/siox/Kconfig

## Purpose
Declares configuration for the Eckelmann SIOX bus core and the GPIO-backed SIOX master driver.

## Important APIs/Data Structures
Symbols are `SIOX` as a tristate menuconfig and `SIOX_BUS_GPIO` as a tristate child option.

## Control Flow
There is no runtime control flow. Kconfig exposes the GPIO bus driver only inside `if SIOX`.

## Dependencies
The file declares no explicit dependency beyond user selection. The help text describes SIOX as a synchronous I/O extension bus used in industrial refrigeration control/monitoring systems.

## Integration Points
The selected symbols drive `drivers/siox/Makefile`, enabling `siox-core.o` and optionally `siox-bus-gpio.o`.

## Risks
Without dependencies, unsupported build environments rely on compile coverage to catch missing GPIO/platform pieces. Users unfamiliar with SIOX are guided to disable it.

## Test/Build Signals
Build with `CONFIG_SIOX=y/m` for the core and `CONFIG_SIOX_BUS_GPIO=y/m` for GPIO master coverage. Configuration should hide the GPIO child when `SIOX` is disabled.
