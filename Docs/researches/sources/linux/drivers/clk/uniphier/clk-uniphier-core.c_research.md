# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-core.c

## Purpose
This file is the central UniPhier clock platform driver. It matches SoC/block compatible strings to static `uniphier_clk_data` tables, obtains the parent syscon regmap, registers each described clock through the appropriate primitive helper, and publishes a onecell hardware-clock provider.

## Important APIs/data structures
- `uniphier_clk_register()`: type switch dispatching to CPU gear, fixed-factor, fixed-rate, gate, or mux registration helpers.
- `uniphier_clk_probe()`: platform probe that allocates `clk_hw_onecell_data`, acquires the parent syscon regmap, registers all clocks, and adds the provider.
- `uniphier_clk_match[]`: OF match table mapping many compatible strings to data arrays from `clk-uniphier-sys.c`, `clk-uniphier-mio.c`, and `clk-uniphier-peri.c`.
- `uniphier_clk_driver`: builtin platform driver.

## Control flow
Probe fetches the `uniphier_clk_data` array from OF match data, gets the parent node’s syscon regmap, counts the highest clock index used by the array, allocates `clk_hw_onecell_data`, initializes all slots to `ERR_PTR(-EINVAL)`, then iterates the data array and registers each clock.

Each clock descriptor’s `type` selects a primitive registration helper. If registration succeeds and the descriptor index is nonnegative, the returned `clk_hw` is stored into the corresponding onecell slot. After the pass completes, probe registers `of_clk_hw_onecell_get` as the provider.

## Dependencies
- Primitive clock registration helpers from the other UniPhier source files.
- `clk-uniphier.h` for `struct uniphier_clk_data` and type-specific payloads.
- Syscon/regmap infrastructure because register access always routes through the parent syscon node.

## Integration points
- All UniPhier SoC-specific data tables flow through this file.
- The compatible table partitions clocks into system, MIO/SD, peripheral, and SoC-glue domains.
- Consumers request these clocks through OF, resolved by the published onecell provider.

## Risks
- The driver assumes the parent OF node is the syscon node; a DT hierarchy change would break regmap acquisition.
- Failed clock registrations are warned and skipped, so a partial provider can still be published.
- Highest-index sizing means sparse indices are allowed, but incorrect `idx` values can waste slots or hide outputs.

## Test/build signals
- Build signal: `builtin_platform_driver(uniphier_clk_driver)` makes this the runtime entry point for the UniPhier clock subtree.
- Runtime signal: probe logs debug lines for each registered clock and warns on registration failures.
- Runtime signal: successful provider registration should expose all nonnegative indices declared in the selected data array.
