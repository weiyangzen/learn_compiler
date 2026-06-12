# Research: sources/linux/drivers/iio/potentiometer/Makefile

## Purpose
Maps digital potentiometer Kconfig symbols to driver object files.

## Important APIs/Data Structures
Each `obj-$(CONFIG_...)` line connects one Kconfig symbol to one `.o`, including Analog Devices, Maxim, Microchip, TI, and Renesas drivers.

## Control Flow
No runtime flow. Kbuild includes objects according to the selected Kconfig symbols.

## Dependencies
Depends on symbols from `Kconfig` and the bus/framework dependencies selected there.

## Integration Points
Connects all listed potentiometer implementation files to kernel and module builds.

## Risks
New drivers need synchronized Kconfig and Makefile entries. The file notes alphabetical ordering, but `MCP41010` appears after `MCP4531`.

## Test/Build Signals
Enable each potentiometer config as module and check for corresponding `.ko` outputs such as `ad5110.ko`, `mcp4131.ko`, and `x9250.ko`.
