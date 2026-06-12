# Research: sources/linux/drivers/net/can/spi/Kconfig

## Purpose
This Kconfig file defines the CAN SPI interface submenu and configuration symbols for standalone SPI CAN controller drivers plus the MCP251xFD subdirectory.

## Important APIs/data structures
The submenu depends on `SPI`. `CAN_HI311X` enables Holt HI311x SPI CAN controller support. `CAN_MCP251X` enables Microchip MCP251x/MCP25625 classic CAN support. It sources `drivers/net/can/spi/mcp251xfd/Kconfig` for CAN FD controllers.

## Control flow
There is no runtime flow. Kconfig controls whether corresponding objects are compiled by `spi/Makefile` and whether the mcp251xfd subdirectory is considered.

## Dependencies
The top-level dependency is SPI controller support. Individual drivers have additional runtime dependencies such as clocks, regulators, IRQ lines, and Device Tree/SPI IDs, but those are not expressed here except through the sourced mcp251xfd Kconfig.

## Integration points
The symbols map directly to `hi311x.o`, `mcp251x.o`, and `mcp251xfd/` build rules. The submenu groups SPI-attached CAN drivers under the networking CAN configuration hierarchy.

## Risks
The simple symbols do not select SocketCAN helper dependencies explicitly in this file; those are expected from broader CAN driver configuration. Users can build a driver for unsupported board wiring, leading to runtime probe failure rather than Kconfig rejection.

## Test/build signals
Build matrix checks should enable each tristate as module and built-in under `SPI=y`. Runtime probe logs from matching SPI device IDs or OF compatible strings verify the selected drivers are reachable.
