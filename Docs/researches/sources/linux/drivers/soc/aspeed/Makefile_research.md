# Research: sources/linux/drivers/soc/aspeed/Makefile

## Purpose
Maps ASPEED SoC Kconfig symbols to their corresponding object files.

## Important APIs/data structures
Uses `obj-$(CONFIG_ASPEED_LPC_CTRL)`, `obj-$(CONFIG_ASPEED_LPC_SNOOP)`, `obj-$(CONFIG_ASPEED_UART_ROUTING)`, `obj-$(CONFIG_ASPEED_P2A_CTRL)`, and `obj-$(CONFIG_ASPEED_SOCINFO)`.

## Control flow
kbuild includes each enabled ASPEED object in the build, producing built-in or module output according to the config symbol type.

## Dependencies
Depends on local Kconfig symbols and matching C source files.

## Integration points
Provides the build link between ASPEED configuration choices and driver implementations.

## Risks
Mechanical mismatch between config symbols and object names would skip or break builds.

## Test/build signals
Builds enabling each `CONFIG_ASPEED_*` option verify all mappings.
