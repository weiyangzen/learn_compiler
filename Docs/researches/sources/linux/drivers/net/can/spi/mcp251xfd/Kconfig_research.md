# Research: sources/linux/drivers/net/can/spi/mcp251xfd/Kconfig

## Purpose
This Kconfig file defines build options for the Microchip MCP251xFD CAN FD SPI controller family.

## Important APIs/data structures
`config CAN_MCP251XFD` is a tristate driver option. It selects `CAN_RX_OFFLOAD`, `REGMAP`, `WANT_DEV_COREDUMP`, and `GPIOLIB`. `config CAN_MCP251XFD_SANITY` enables additional runtime sanity checks when the driver is enabled.

## Control flow
There is no runtime flow. Enabling `CAN_MCP251XFD` causes the subdirectory Makefile to link the multi-file `mcp251xfd.o` driver. Enabling sanity checks compiles additional validation paths guarded by that symbol in the broader driver.

## Dependencies
The driver is reached through the parent SPI CAN menu, which depends on SPI. The selected symbols reflect major implementation dependencies: regmap for register/RAM access, CAN RX offload for receive processing, devcoredump for diagnostics, and gpiolib for GPIO features.

## Integration points
The option maps to `mcp251xfd/Makefile` object composition and to C preprocessor conditionals throughout the MCP251xFD driver.

## Risks
Selecting dependencies can enlarge the kernel build even if some runtime features are unused. Sanity checks add overhead, so the help text warns users to disable when unsure.

## Test/build signals
Build tests should compile `CAN_MCP251XFD=m/y` with sanity checks both off and on. Runtime signals include successful SPI probe, regmap access, CAN FD mode operation, RX offload delivery, and devcoredump availability on faults.
