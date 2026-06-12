# Research: sources/linux/drivers/clk/ingenic/cgu.c

## Purpose
This file is the shared clock-generation-unit engine for Ingenic SoCs. It implements generic PLL, mux, divider, fixed-divider, and gate behavior against a declarative `ingenic_cgu_clk_info` table, then registers the resulting clocks with the Linux common clock framework and exports them as a DT provider.

## Important APIs and data structures
- `to_clk_info()` maps a runtime `struct ingenic_clk` back to its static `struct ingenic_cgu_clk_info`.
- PLL ops: `ingenic_pll_recalc_rate()`, `ingenic_pll_determine_rate()`, `ingenic_pll_set_rate()`, `ingenic_pll_enable()`, and stability polling through `ingenic_pll_check_stable()`.
- Generic non-PLL ops: parent selection, divider calculation, gate control, rate determination, and rate programming.
- Registration helpers: `ingenic_register_clock()`, `ingenic_cgu_new()`, and `ingenic_cgu_register_clocks()`.
- Shared runtime state lives in `struct ingenic_cgu` and `struct ingenic_clk`, defined in `cgu.h`.

## Control flow
- A SoC-specific file first creates a `struct ingenic_cgu` with `ingenic_cgu_new()`, which maps the register block and records the declarative clock table.
- `ingenic_cgu_register_clocks()` allocates the output array, iterates over every clock table entry, and calls `ingenic_register_clock()`.
- Registration distinguishes external clocks, custom clocks, PLLs, and generic clocks. It resolves parent names from already-registered clocks, selects the right ops structure, and registers the result with both the common clock framework and `clkdev`.
- Runtime clock operations are table-driven: muxes translate sparse hardware indices, divider programming can use lookup tables or linear encodings, and PLL programming optionally invokes SoC hooks before stability polling.

## Dependencies
- Linux common clock framework, OF APIs, `clkdev`, MMIO, and polling helpers.
- Declarative metadata from `ingenic/cgu.h`.
- SoC-specific clock tables and optional PLL hooks/custom ops supplied by sibling files.

## Integration points
- Consumed by every SoC-specific Ingenic CGU implementation listed in this work item.
- Publishes a onecell OF provider via `of_clk_add_provider()`.
- Uses `clk_register_clkdev()` so clocks can also be found by name through the clkdev path.

## Risks
- Registration order matters because parent names are resolved from previously registered table entries; a bad table order or invalid parent index can break later clocks.
- Many invariants are enforced with `BUG_ON`, which is appropriate for static clock tables but harsh if a new table is wrong.
- Divider and PLL rate calculations intentionally quantize requests; callers expecting arbitrary frequencies may receive `-EINVAL` or rounded results.

## Test/build signals
- Build signal is that all SoC-specific tables compile cleanly against this generic engine.
- Runtime signal is successful provider registration and stable enable/set-rate operations with no `pr_err()` output from registration failures.
- Suspend behavior is not handled here directly; SoC files add PM registration separately through `pm.c`.
