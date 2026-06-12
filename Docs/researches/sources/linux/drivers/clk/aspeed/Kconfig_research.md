# Research: sources/linux/drivers/clk/aspeed/Kconfig

## Purpose
Defines build-time switches for Aspeed BMC clock drivers: the shared AST2400/AST2500 driver family and the separate AST2700 driver.

## Important APIs/Data Structures
- Symbols: `COMMON_CLK_ASPEED`, `COMMON_CLK_AST2700`.
- `COMMON_CLK_ASPEED` selects `MFD_SYSCON` and `RESET_CONTROLLER`.

## Control Flow
Enabling `COMMON_CLK_ASPEED` exposes support for G4/G5 BMC SoCs through `clk-aspeed.c`. Enabling `COMMON_CLK_AST2700` builds the AST2700-specific driver. AST2600 support is notably keyed from the machine symbol in the Makefile rather than a dedicated Kconfig prompt here.

## Dependencies
- Both symbols depend on `ARCH_ASPEED || COMPILE_TEST`.
- The older family selects syscon and reset-controller helpers explicitly.

## Integration Points
- Feeds [sources/linux/drivers/clk/aspeed/Makefile](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/aspeed/Makefile).
- Maps to device-tree compatible SCU nodes used by the platform drivers and early `CLK_OF_DECLARE` init paths.

## Risks
- AST2600 support being tied to `CONFIG_MACH_ASPEED_G6` in the Makefile rather than this file can make enablement less obvious.
- Missing `MFD_SYSCON` or reset-controller dependencies would break runtime probe for older Aspeed families.

## Test/Build Signals
- Build signal is whether the corresponding objects are emitted by the Makefile.
- `COMPILE_TEST` enables compile coverage outside actual BMC architectures.
