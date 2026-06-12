# Research: sources/linux/drivers/clk/pistachio/Kconfig

## Purpose
Adds the Kconfig switch that enables clock-controller support for the IMG Pistachio SoC family.

## Important APIs/Data Structures
- `config COMMON_CLK_PISTACHIO` is the sole symbol and depends on `MIPS || COMPILE_TEST`.

## Control Flow
There is no runtime control flow. Selecting the symbol causes the Pistachio clock objects in the local Makefile to be compiled.

## Dependencies
The symbol is tied to MIPS platforms but intentionally permits `COMPILE_TEST` so the driver can be validated off-target.

## Integration Points
This file drives `drivers/clk/pistachio/Makefile`, which builds the provider helpers, PLL implementation, and SoC clock descriptions.

## Risks
With only one config symbol, all Pistachio clock pieces rise and fall together; compile coverage is the main protection against API drift inside the directory.

## Test/Build Signals
Useful build coverage is `CONFIG_COMMON_CLK_PISTACHIO=y` on both native MIPS and `COMPILE_TEST` configurations.
