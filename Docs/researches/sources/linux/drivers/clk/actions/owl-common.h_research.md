# Research: sources/linux/drivers/clk/actions/owl-common.h

## Purpose
Defines the shared descriptor types that glue Owl-specific clock implementations to the Linux common clock framework and reset-controller code.

## Important APIs/Data Structures
- `struct owl_clk_common`: embeds `struct regmap *regmap` and `struct clk_hw hw`.
- `struct owl_clk_desc`: aggregates `clks`, `num_clks`, `hw_clks`, reset map metadata, and the active regmap.
- `hw_to_owl_clk_common()` helper for container conversion.
- Prototypes: `owl_clk_regmap_init()` and `owl_clk_probe()`.

## Control Flow
This is a structural header, not runtime logic. Helper implementations treat `struct owl_clk_common` as the base class for all Owl-specific clocks. SoC files fill `struct owl_clk_desc`, then shared probe code uses that descriptor to seed regmap pointers, register clocks, and expose resets.

## Dependencies
- Includes `linux/clk-provider.h` and `linux/regmap.h`.
- Forward-declares `struct owl_reset_map` usage via the descriptor without including the reset header directly.
- Requires consumers to embed `struct owl_clk_common` as the final common layer for the container helpers to work.

## Integration Points
- Included by every Owl helper header (`owl-gate.h`, `owl-mux.h`, `owl-divider.h`, `owl-factor.h`, `owl-pll.h`, `owl-composite.h`).
- Used by SoC files to describe all clocks and reset mappings.
- Enables generic helper code to traverse heterogeneous clock instances through a common pointer type.

## Risks
- Because `owl_clk_desc` stores raw pointer arrays and counts, incorrect table construction in SoC files can break probe registration or reset mapping.
- The header depends on layout conventions: any change to how `struct owl_clk_common` is embedded would invalidate container conversions across the subtree.
- The forward reference to `struct owl_reset_map` means mismatched definitions are only caught where both headers meet.

## Test/Build Signals
- Build-time signal is successful compilation of all Owl helper and SoC files that depend on these shared types.
- Runtime signal is indirect: container helpers and descriptor traversal must match actual object layouts for clock registration and rate operations to work.
