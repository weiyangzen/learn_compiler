# Research: sources/linux/drivers/clk/ti/clk.c

## Purpose
This file is the core TI clock support layer. It abstracts MMIO/regmap access, tracks provider memory maps, registers aliases, performs DT clock lookup and retry handling, and maintains the global list of `clk_hw_omap` instances used by the rest of the TI clock stack.

## Important APIs/data structures
- `struct ti_clk_ll_ops *ti_clk_ll_ops`: platform-supplied low-level hooks with register, clockdomain, and PRCM helpers.
- `struct clk_iomap`: per-provider backing store containing either `regmap` or direct MMIO base.
- `clk_memmaps[]` and `clocks_node_ptr[]`: global provider lookup tables indexed by `CLK_MAX_MEMMAPS`.
- `ti_clk_features`: global feature flags and DPLL limits.
- `clk_hw_omap_clocks`: list of all registered OMAP-style clocks.
- Retry infrastructure: `struct clk_init_item` and `retry_list`.
- Key APIs: `ti_clk_setup_ll_ops()`, `ti_dt_clocks_register()`, `ti_clk_get_reg_addr()`, `omap2_clk_provider_init()`, `omap2_clk_legacy_provider_init()`, `ti_dt_clk_init_retry_clks()`, `ti_clk_add_alias()`, `of_ti_clk_register()`, `of_ti_clk_register_omap_hw()`, `omap2_clk_for_each()`, `omap2_clk_is_hw_omap()`.

## Control flow
Platform code first calls `ti_clk_setup_ll_ops()` and provider-init functions to establish register access for one or more clock controller regions.

When per-clock setup functions run, they use `ti_clk_get_reg_addr()` to translate DT `reg` entries into `clk_omap_reg` handles. Registration helpers then expose the clocks to the common clock framework and optionally add aliases.

If a clock cannot be fully initialized because a parent provider is not ready, code can enqueue it with `ti_clk_retry_init()`. `ti_dt_clk_init_retry_clks()` later replays deferred initializers up to five passes.

The file also supports alias-based lookup of irregular DT names through `ti_dt_clocks_register()`, which parses optional tags from strings like `node:offset:index`, resolves providers, and installs `clkdev` mappings.

## Dependencies
- Linux clock framework, OF, regmap, clkdev, memblock, and list infrastructure.
- `clock.h` shared TI internal definitions.
- SoC-specific low-level ops implementation supplied elsewhere through `ti_clk_setup_ll_ops()`.

## Integration points
- Nearly every TI clock file depends on this one for registration, feature queries, or register address translation.
- `clkctrl.c`, DPLL code, divider/mux/gate code, and clockdomain code all consume `ti_clk_ll_ops`, `ti_clk_get_features()`, or `of_ti_clk_register_*()`.
- Platform/board init code depends on aliasing from `ti_dt_clocks_register()` for legacy names.

## Risks
- Global mutable state (`ti_clk_ll_ops`, `clk_memmaps`, `retry_list`, `ti_clk_features`) makes ordering critical and complicates reuse.
- `ti_dt_clocks_register()` assumes naming conventions and can silently skip tagged aliases when clkctrl nodes are missing.
- Retry logic is bounded to five passes and does not explicitly detect cycles or permanent unresolved dependencies.

## Test/build signals
- Build signal: this file exports the shared symbols referenced throughout `drivers/clk/ti`.
- Runtime signal: failures usually appear as provider lookup errors, alias registration warnings, or unresolved retry-init messages.
- Runtime signal: correct operation is implied when later TI clock drivers can read/write registers through `ti_clk_ll_ops`.
