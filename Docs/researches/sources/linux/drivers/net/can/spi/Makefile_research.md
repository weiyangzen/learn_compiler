# Research: sources/linux/drivers/net/can/spi/Makefile

## Purpose
This Makefile builds CAN drivers for SPI-attached controllers and delegates MCP251xFD builds to a subdirectory.

## Important APIs/data structures
`obj-$(CONFIG_CAN_HI311X) += hi311x.o` and `obj-$(CONFIG_CAN_MCP251X) += mcp251x.o` tie Kconfig symbols to standalone driver objects. `obj-y += mcp251xfd/` always descends into the MCP251xFD subdirectory, where its own Kconfig controls object emission.

## Control flow
No runtime flow exists. Kbuild evaluates the configuration and compiles the relevant SPI CAN driver objects.

## Dependencies
It depends on the parent Kbuild system entering this directory only when networking CAN SPI drivers are part of the configured tree. The subdirectory Makefile handles `CONFIG_CAN_MCP251XFD`.

## Integration points
This file is the build bridge between `spi/Kconfig` and source files `hi311x.c`, `mcp251x.c`, and `mcp251xfd/*`. The unconditional subdir descent ensures nested Kconfig/object rules are visible without making the top-level Makefile duplicate MCP251xFD object lists.

## Risks
If the subdirectory is removed or renamed, unconditional descent breaks builds. Adding new SPI CAN drivers should add both Kconfig and Makefile entries to preserve discoverability.

## Test/build signals
Successful builds with `CONFIG_CAN_HI311X`, `CONFIG_CAN_MCP251X`, and `CONFIG_CAN_MCP251XFD` as module or built-in validate the mapping. Modpost should produce separate modules for selected standalone drivers and the composed MCP251xFD module.
