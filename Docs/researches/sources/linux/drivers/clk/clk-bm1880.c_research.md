# Research: sources/linux/drivers/clk/clk-bm1880.c

## Purpose
Implements the Bitmain BM1880 SoC clock controller. It exposes PLLs, standalone dividers, muxes, gates, and composite clocks backed by two MMIO regions and publishes them as a onecell provider.

## Important APIs/data structures
- `struct bm1880_clock_data` stores PLL/sys base addresses plus `clk_hw_onecell_data`.
- `struct bm1880_pll_hw_clock`, `struct bm1880_div_hw_clock`, and descriptor structs model each clock class.
- `bm1880_pll_rate_calc()`, `bm1880_pll_recalc_rate()`, and `bm1880_clk_div_*()` implement custom `clk_ops`.
- Registration helpers wrap core CCF helpers such as `clk_hw_register_mux()`, `clk_hw_register_gate()`, and `clk_hw_register_composite()`.

## Control flow
- Static descriptor tables define the entire tree, including critical and ignore-unused flags.
- `bm1880_clk_probe()` maps PLL and system register windows, allocates the provider array, initializes entries to `-ENOENT`, then registers PLLs, dividers, muxes, composites, and gates in that order.
- PLL rate calculation decodes feedback, reference, and post-divider fields from raw control words.
- Divider recalc logic uses a hardware-valid bit to choose between the programmed field and a fallback `initval`.
- Composite registration optionally builds mux, gate, and divider sub-objects before handing them to the generic composite framework.

## Dependencies
- Common clock framework core and helpers from `linux/clk-provider.h`.
- Platform resource mapping through `devm_platform_ioremap_resource()`.
- Device-tree clock IDs from `dt-bindings/clock/bm1880-clock.h`.
- Shared register serialization through the file-local `bm1880_clk_lock`.

## Integration points
- Binds as platform driver `bm1880-clk` for `compatible = "bitmain,bm1880-clk"`.
- Exports a DT clock provider via `devm_of_clk_add_hw_provider(..., of_clk_hw_onecell_get, ...)`.
- Downstream BM1880 device drivers consume the named clocks and rely on the critical clock annotations for boot stability.

## Risks
- `bm1880_clk_probe()` ignores the return values from the registration phases, so partial registration failures can be masked until consumers hit `ERR_PTR` slots.
- Several clocks are force-marked critical or ignore-unused because the exact hardware ownership is unclear; that preserves bootability but can hide dead clocks or power issues.
- Divider behavior depends on BM1880-specific valid-bit semantics and nonstandard divider tables with sentinel high values such as `127`, `255`, and `65535`.

## Test/build signals
- No dedicated tests live in this file.
- Build signals are the OF match table, `module_platform_driver()`, and successful linkage against generic divider/composite helpers.
- Runtime validation is mainly probe success plus correct downstream consumer rates.
