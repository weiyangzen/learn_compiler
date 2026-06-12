# Research: sources/linux/drivers/net/can/spi/mcp251xfd/Makefile

## Purpose
This Makefile composes the multi-file MCP251xFD CAN FD SPI driver.

## Important APIs/data structures
`obj-$(CONFIG_CAN_MCP251XFD) += mcp251xfd.o` emits the module or built-in object. `mcp251xfd-objs` lists chip FIFO setup, core, CRC, ethtool, RAM, regmap, ring, RX, TEF, timestamp, and TX objects. `mcp251xfd-$(CONFIG_DEV_COREDUMP)` optionally adds dump support.

## Control flow
No runtime flow exists here. Kbuild concatenates the listed objects into one driver object so internal non-static symbols can be shared among implementation files.

## Dependencies
The object list assumes interfaces declared in `mcp251xfd.h` remain consistent across all implementation units. Kconfig selects regmap, CAN RX offload, gpiolib, and devcoredump support required by the compiled sources.

## Integration points
This file is the build integration for the MCP251xFD subdriver reached from `spi/Makefile`. It maps feature-specific C files to a single module with one SPI driver registration in the core object.

## Risks
Forgetting to add a new implementation file here can produce unresolved symbols or missing behavior. Optional dump support must stay guarded so builds without `CONFIG_DEV_COREDUMP` do not reference dump-only symbols.

## Test/build signals
Successful linking of `mcp251xfd.o` validates cross-file symbols such as FIFO init, ring operations, regmap helpers, and TX/RX/TEF paths. Build tests should include `CONFIG_DEV_COREDUMP` enabled and disabled.
