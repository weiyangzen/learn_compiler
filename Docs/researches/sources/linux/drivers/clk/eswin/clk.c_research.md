# Research: sources/linux/drivers/clk/eswin/clk.c

## Purpose
This file provides the reusable ESWIN common-clock helper library. It handles clock-controller allocation, PLL rate programming, divider math, and bulk registration helpers for fixed-rate, PLL, fixed-factor, mux, divider, gate, and generic typed clock tables.

## Important APIs/Data Structures
- `struct eswin_clock_data` from `common.h` is allocated by `eswin_clk_init()` and stores the MMIO base, onecell clock array, spinlock, and CPU-PLL notifier state.
- PLL logic centers on `struct eswin_clk_pll` and `eswin_calc_pll()`, with ops `clk_pll_set_rate()`, `clk_pll_recalc_rate()`, and `clk_pll_determine_rate()`.
- Divider helpers include `_eswin_get_val()`, `eswin_div_get_val()`, `eswin_clk_bestdiv()`, `eswin_register_clkdiv()`, and the exported `eswin_clk_register_divider()`.
- Bulk registration entry points are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
- `eswin_clk_init()` allocates the provider container and maps resource 0 as the CRG base.
- PLL rate setting disables the PLL, programs feedback/reference/fraction/postdiv fields, re-enables the PLL, and polls the lock bit.
- Divider operations compute best-fit divisors, optionally enforce private constraints like `ESWIN_PRIV_DIV_MIN_2`, and perform locked register read-modify-write cycles.
- `eswin_clk_register_clks()` walks a mixed-type table and dispatches to the correct registration primitive based on `enum eswin_clk_type`.

## Dependencies
- Uses CCF registration helpers, platform MMIO APIs, iopoll helpers, math/division helpers, and spinlocks.
- Depends on structural definitions and macros from `common.h`.

## Integration Points
- Serves as the shared implementation library for `clk-eic7700.c`.
- The exported helpers are the ABI that SoC topology files use to populate `clk_hw_onecell_data`.
- Private divider support extends generic divider behavior for hardware encodings that do not map cleanly to stock CCF divider ops.

## Risks
- PLL programming assumes specific register layouts and lock timing; reuse on incompatible hardware would silently misprogram rates.
- `eswin_clk_register_pll()` advances the allocated `p_clk` pointer per iteration, so later maintenance must preserve that pointer discipline carefully.
- Mixed registration via `eswin_clk_register_clks()` is ID-order sensitive because parent lookups use `clk_data.hws[pid]`.

## Test/Build Signals
- Build-time validation is strong because most helpers are referenced by the EIC7700 provider.
- Runtime signals include successful CRG MMIO mapping, PLL lock polling success, correct divider rounding, and non-error population of `clk_data.hws`.
- The exported symbol set also provides link-time signals if helper signatures drift.
