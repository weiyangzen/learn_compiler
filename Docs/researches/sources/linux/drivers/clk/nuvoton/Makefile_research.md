# Research: sources/linux/drivers/clk/nuvoton/Makefile

## Purpose
Kbuild manifest for the MA35D1 clock controller and its helper translation units.

## Important APIs/Data Structures
- `obj-$(CONFIG_CLK_MA35D1) += clk-ma35d1.o`
- `obj-$(CONFIG_CLK_MA35D1) += clk-ma35d1-divider.o`
- `obj-$(CONFIG_CLK_MA35D1) += clk-ma35d1-pll.o`

## Control Flow
There is no runtime control flow. The single `CONFIG_CLK_MA35D1` symbol pulls in the top-level provider plus its divider and PLL helper objects.

## Dependencies
The main provider in `clk-ma35d1.c` depends on the exported helper functions implemented in the divider and PLL files listed here.

## Integration Points
This file converts the Kconfig selection from `drivers/clk/nuvoton/Kconfig` into the linked MA35D1 clock controller implementation.

## Risks
Because all three objects are selected by the same symbol, link failures are the main guard against interface drift between `clk-ma35d1.c` and its helpers. Any future split of helper features into separate config symbols would need additional coverage.

## Test/Build Signals
A `CONFIG_CLK_MA35D1=y` build is the primary signal. `COMPILE_TEST` coverage is useful because the driver mixes platform-specific DT bindings and helper exports across multiple objects.
