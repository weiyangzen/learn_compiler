# Research: sources/linux/drivers/clk/aspeed/Makefile

## Purpose
Maps Aspeed configuration symbols to the three clock-driver implementation files in this subtree.

## Important APIs/Data Structures
- `obj-$(CONFIG_COMMON_CLK_ASPEED) += clk-aspeed.o`
- `obj-$(CONFIG_MACH_ASPEED_G6) += clk-ast2600.o`
- `obj-$(CONFIG_COMMON_CLK_AST2700) += clk-ast2700.o`

## Control Flow
Kbuild compiles the older AST2400/AST2500 support when `COMMON_CLK_ASPEED` is enabled, the AST2600 driver when the G6 machine symbol is set, and the AST2700 driver when its explicit common-clock symbol is enabled.

## Dependencies
- Consumes symbols from the Aspeed Kconfig plus the machine-level `CONFIG_MACH_ASPEED_G6`.
- Depends on the top-level clk Makefile to recurse into this directory.

## Integration Points
- Separates three generations of Aspeed clock handling:
  - `clk-aspeed.c` for AST2400/AST2500
  - `clk-ast2600.c` for AST2600
  - `clk-ast2700.c` for AST2700
- All three share structural helpers from `clk-aspeed.h`.

## Risks
- Mixed use of generic `COMMON_CLK_*` symbols and a machine symbol can make feature coverage uneven across compile configurations.
- If AST2600 support migrates to a different symbol later, this line is easy to overlook.

## Test/Build Signals
- Build signal is the presence of the expected `.o` files under matching configs.
- Link-time breakage across generations often surfaces from shared header changes in `clk-aspeed.h`.
