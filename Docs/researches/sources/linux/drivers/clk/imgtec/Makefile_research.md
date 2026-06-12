# Research: sources/linux/drivers/clk/imgtec/Makefile

## Purpose
Hooks the Boston clock driver into Kbuild.

## Important APIs/Data Structures
Contains one object rule: `obj-$(CONFIG_COMMON_CLK_BOSTON) += clk-boston.o`.

## Control Flow
No runtime logic. Kbuild includes `clk-boston.o` when the Kconfig symbol from `Kconfig` is enabled.

## Dependencies
Depends directly on `CONFIG_COMMON_CLK_BOSTON` and indirectly on the corresponding source file compiling cleanly.

## Integration Points
Bridges the local Kconfig symbol to the kernel object list for this directory.

## Risks
Minimal; any symbol rename or mismatch with Kconfig would orphan the source file from normal builds.

## Test/Build Signals
The build signal is whether `clk-boston.o` appears in the compiled objects for a configuration enabling `COMMON_CLK_BOSTON`.
