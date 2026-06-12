# Research: sources/linux/drivers/clk/sprd/pll.c

## Purpose
This file implements programmable PLL clock behavior for the Spreadtrum clock framework. It reads and writes multi-register analog PLL configurations, computes rates from fractional or integer factors, and applies startup delays after reprogramming.

## Important APIs/Data Structures
The key type is `struct sprd_pll` from `pll.h`, which supplies register count, ibias table, factor layout, delay, scaling constants, and optional FVCO threshold rules. Internal macros such as `pindex`, `pshift`, `pmask`, and `pinternal_val` decode factor bitfields across multiple 32-bit registers. The main routines are `_sprd_pll_recalc_rate()`, `_sprd_pll_set_rate()`, and the exported `sprd_pll_ops`.

## Control Flow
`sprd_pll_recalc_rate()` calls `_sprd_pll_recalc_rate()`, which snapshots all PLL registers, determines the reference input, applies prediv/postdiv semantics, and then computes either integer-`N` or fractional `NINT/KINT` output rate depending on `PLL_DIV_S` and `PLL_SDM_EN`. `sprd_pll_set_rate()` calls `_sprd_pll_set_rate()`, which allocates per-register masks and values, derives `nint`, `kint`, and ibias, updates the programmed fields, verifies each write with `SPRD_PLL_WRITE_CHECK`, and delays for `pll->udelay` if programming succeeded. `prepare` is a simpler delay-only path used when the hardware needs settling before access.

## Dependencies
The file depends on regmap, delay helpers, slab allocation, and the factor layout data supplied by each SoC file’s `clk_bit_field` arrays. It also assumes the descriptor in `pll.h` correctly describes how factor bits are spread across one or more registers.

## Integration Points
SC9860 and SC9863A instantiate many PLLs with the macros in `pll.h`, passing ibias tables and factor arrays specific to each analog block. Those statically declared PLL objects then use this one implementation for all rate calculation and programming.

## Risks
This is the most arithmetic-heavy helper in the directory and therefore a high-risk area for off-by-one, factor-layout, or scaling mistakes. `sprd_pll_determine_rate()` currently returns `0` without constraining the request, so policy is largely deferred to callers. Allocation failure during recalc falls back to `parent_rate`, which hides the error and may mislead consumers. The code also verifies writes but still ignores raw regmap read/write return codes in several places.

## Test/Build Signals
Useful signals are successful PLL registration, sane reported rates for known fixed-factor outputs, successful reprogramming without `-EFAULT`, and hardware stability after rate changes. Build-wise, every SoC PLL declaration references `sprd_pll_ops`, so linkage and symbol export are immediate checks.
