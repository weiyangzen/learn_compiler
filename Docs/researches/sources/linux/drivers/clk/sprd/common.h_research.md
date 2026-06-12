# Research: sources/linux/drivers/clk/sprd/common.h

## Purpose
This header defines the small shared data model used by all Spreadtrum clock primitives and SoC descriptors. It standardizes how a clock instance stores its register location and how a controller driver bundles clocks for bulk registration.

## Important APIs/Data Structures
`struct sprd_clk_common` is the key embedding type: it holds a `regmap *`, a base register offset, and an embedded `struct clk_hw`. `struct sprd_clk_desc` groups an array of `sprd_clk_common *`, the array length, and a `clk_hw_onecell_data` export block. `hw_to_sprd_clk_common()` is the common container helper used by mux/div/gate/pll wrappers. The public APIs declared here are `sprd_clk_regmap_init()` and `sprd_clk_probe()`.

## Control Flow
There is no executable flow in the header, but it establishes the object layout that every helper source relies on. Clock-specific wrappers convert `struct clk_hw *` back to their concrete container by first using `hw_to_sprd_clk_common()` and then `container_of()` into the specialized type.

## Dependencies
The header depends on `clk-provider.h`, `of_platform.h`, and `regmap.h`, which reflects the fact that the SPRD clock implementation spans common clock framework registration, OF providers, and register-backed hardware access.

## Integration Points
Every SPRD helper header (`mux.h`, `div.h`, `gate.h`, `pll.h`, `composite.h`) includes this file and embeds `struct sprd_clk_common` in its concrete clock type. The SoC driver descriptors also use `struct sprd_clk_desc` to pass their clock inventories into the common probe helpers.

## Risks
Because `sprd_clk_common` is an embedded base class, layout changes are cross-cutting and can silently break all `container_of()` conversions. The descriptor model also assumes all exported `clk_hw` objects either live in `hw_clks` or are reachable through clocks that have already had their `regmap` filled in, so inconsistencies between those arrays are dangerous.

## Test/Build Signals
The main signal is compile-time consistency: if helper sources or SoC drivers drift from this structure layout, type errors or bad container conversions appear quickly. At runtime, successful probe and correct register accesses indirectly validate that the header contract is intact.
