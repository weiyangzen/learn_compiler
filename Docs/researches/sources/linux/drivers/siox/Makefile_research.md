# Research: sources/linux/drivers/siox/Makefile

## Purpose
Builds the SIOX bus core and optional GPIO bus master driver.

## Important APIs/Data Structures
Object rules are `obj-$(CONFIG_SIOX) += siox-core.o` and `obj-$(CONFIG_SIOX_BUS_GPIO) += siox-bus-gpio.o`.

## Control Flow
There is no runtime control flow. Kbuild compiles objects according to Kconfig selections.

## Dependencies
Depends on `CONFIG_SIOX` and `CONFIG_SIOX_BUS_GPIO`.

## Integration Points
Links the bus core and GPIO master into the driver build. `siox-bus-gpio.o` depends on exported core allocation/registration helpers.

## Risks
Selecting the GPIO driver without a usable core would fail at link/runtime, so Kconfig nesting is important. Adding future SIOX drivers requires extending this file.

## Test/Build Signals
Build the core alone and the core plus GPIO master, both built-in and module where supported.
