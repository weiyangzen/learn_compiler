# Research: sources/linux/drivers/clk/sunxi/Makefile

## Purpose
This Makefile wires the legacy SUNXI clock source files into the kernel build based on the Kconfig symbols from the neighboring `Kconfig`.

## Important APIs/Data Structures
- `obj-$(CONFIG_CLK_SUNXI) += clk-factors.o` always builds the factor helper when legacy SUNXI support is on.
- `obj-$(CONFIG_CLK_SUNXI_CLOCKS)` lines include the legacy one-provider-per-node clock drivers, including every legacy source file in this work item.
- `obj-$(CONFIG_CLK_SUNXI_PRCM_SUN6I/SUN8I)` lines include legacy PRCM-related objects outside this subset.

## Control Flow
- No runtime flow exists.
- Build inclusion is purely symbol-driven by the Kconfig selections.

## Dependencies
- Depends on `CONFIG_CLK_SUNXI`, `CONFIG_CLK_SUNXI_CLOCKS`, and PRCM-related config symbols.

## Integration Points
- Connects the source files in this directory to the kernel object graph.
- Confirms that the factor-clock helper is foundational for the legacy stack, while the other objects are optional under `CLK_SUNXI_CLOCKS`.

## Risks
- Because `clk-factors.o` is keyed only by `CONFIG_CLK_SUNXI`, it can be present even if individual legacy clocks are not, which is intentional but easy to misread.
- Stale object lists here would silently drop drivers from builds despite correct source code.

## Test/Build Signals
- Build signal is the expected object list in the final build when the corresponding config symbols are enabled.
- Runtime signal is indirect through whether the chosen drivers are compiled in and available to early OF registration or platform probing.
