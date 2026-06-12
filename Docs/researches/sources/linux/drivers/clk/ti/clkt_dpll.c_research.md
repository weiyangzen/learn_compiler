# Research: sources/linux/drivers/clk/ti/clkt_dpll.c

## Purpose
This file contains the generic DPLL math and state-detection logic shared across multiple TI DPLL implementations. It validates Fint constraints, determines lock-vs-bypass state, computes current DPLL rate, and rounds requested DPLL rates into valid `(M, N)` settings.

## Important APIs/data structures
- `_dpll_test_fint()`: validates whether a divider produces an acceptable internal frequency.
- `_dpll_compute_new_rate()` and `_dpll_test_mult()`: compute and refine multiplier candidates.
- `_omap2_dpll_is_in_bypass()`: tests a control-field value against the feature-supplied bypass mask.
- `omap2_init_dpll_parent()`: chooses the initial parent index based on current bypass state.
- `omap2_get_dpll_rate()`: computes current output rate from hardware registers or bypass parent.
- `omap2_dpll_determine_rate()`: main rounding algorithm; writes `last_rounded_m`, `last_rounded_n`, and `last_rounded_rate` into `struct dpll_data`.

## Control flow
The main active path is `omap2_dpll_determine_rate()`. It clamps to `max_rate`, gets the reference rate, and iterates possible divider values from `min_divider` to `max_divider`. For each valid divider it tests Fint constraints, computes a scaled multiplier candidate, rejects impossible or overflowing cases, and tracks the closest rate not exceeding the request.

If a valid solution is found, it caches the chosen `M`, `N`, and rounded rate in `dpll_data`; later set-rate implementations in other files reuse those cached values to program hardware.

Separately, `omap2_get_dpll_rate()` reads the current mode and either returns the bypass parent rate or reconstructs the locked DPLL output from multiplier/divider fields.

## Dependencies
- `ti_clk_get_features()` for Fint ranges and bypass encodings.
- `ti_clk_ll_ops` for register reads.
- `struct dpll_data` from the external TI clock headers included via `linux/clk/ti.h`.
- Downstream programmers in `dpll3xxx.c` and `dpll44xx.c`.

## Integration points
- `dpll.c` setup code relies on `omap2_init_dpll_parent()` and `omap2_dpll_determine_rate()`.
- `dpll3xxx.c` and `dpll44xx.c` use the cached rounded values to actually program hardware.
- All DPLL rate calculations pass through this file unless a SoC-specific path overrides them.

## Risks
- The rounding algorithm intentionally refuses rates above the target; callers expecting nearest-above behavior will be surprised.
- Cached rounded values are side effects in `dpll_data`, so set-rate paths depend on determine-rate having run successfully.
- Fint limits come from feature flags; bad platform feature setup yields misleading validation.

## Test/build signals
- Build signal: exported generic DPLL helpers are referenced from `dpll.c` and `dpll44xx.c`.
- Runtime signal: inability to round a rate yields `-EINVAL` and debug output noting the target rate.
- Runtime signal: correct parent selection on boot depends on `omap2_init_dpll_parent()` matching hardware bypass state.
