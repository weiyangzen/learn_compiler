# Research: sources/linux/drivers/clk/meson/clk-mpll.c

## Purpose
Implements Meson MPLL clocks, which expose additional fractional frequency scaling on top of PLL outputs. The code converts between requested rates and the `sdm` plus `n2` hardware parameters, applies optional initialization sequences, and exposes both read-only and writable CCF ops.

## Important APIs/Data Structures
- `struct meson_clk_mpll_data`: register fields for fractional (`sdm`), enable bits, integer divider (`n2`), optional spread-spectrum controls, misc bit, init register sequence, and feature flags.
- `rate_from_params()`: forward calculation from `sdm`/`n2` to clock rate using the documented MPLL formula.
- `params_from_rate()`: inverse calculation that derives `sdm` and `n2` from a requested rate and parent rate.
- `mpll_recalc_rate()`, `mpll_determine_rate()`, `mpll_set_rate()`, `mpll_init()`: CCF-facing operations.
- `CLK_MESON_MPLL_ROUND_CLOSEST` and `CLK_MESON_MPLL_SPREAD_SPECTRUM`: behavior flags shaping rounding and initialization.

## Control Flow
1. `mpll_init` first uses `clk_regmap_init`, optionally applies a register script, enables the fractional path, optionally toggles spread-spectrum, and sets a required misc bit when described.
2. `recalc_rate` reads current `sdm` and `n2` values and turns them into a rate.
3. `determine_rate` computes a realizable parameter pair for the requested rate, then rewrites `req->rate` to that exact achievable value.
4. `set_rate` repeats the inverse conversion and writes the fractional and integer fields to hardware.
5. Read-only ops expose the calculation path without allowing hardware reprogramming.

## Dependencies
- Common clock framework rate-request helpers.
- Regmap-backed Meson clock wrapper from `clk-regmap.h`.
- MPLL data declarations from `clk-mpll.h`.
- `regmap_multi_reg_write` for init sequences.

## Integration Points
- Exported as `meson_clk_mpll_ops` and `meson_clk_mpll_ro_ops` in the `CLK_MESON` namespace.
- Consumed by SoC controllers such as `g12a.c` for MPLL fanout clocks feeding medium-speed infrastructure clocks like `clk81`.
- Optional flags allow the same implementation to support hardware variants with different rounding or spread-spectrum requirements.

## Risks
- The implementation clamps `n2` to `[4, 511]`; requests outside hardware limits are rounded to boundary values rather than rejected early in every path.
- Precision and rounding policy matter because MPLLs are fractional; using round-up versus round-closest changes the final rate.
- Init sequencing is hardware-sensitive and partially driven by caller-provided metadata, so incorrect scripts or flags can silently degrade rate accuracy or stability.

## Test/Build Signals
- Build signals are successful export of both ops tables and linkage against regmap helpers.
- Runtime validation comes from stable MPLL-derived frequencies and correct `clk_round_rate`/`clk_set_rate` behavior in consumers.
- Regressions are likely to appear as small but important frequency errors, failed consumer probing due to out-of-range clocks, or broken medium-speed parent trees.
