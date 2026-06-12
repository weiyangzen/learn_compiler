# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-pll.c

## Purpose
Implements the CCF operations for CV18xx PLLs, covering both integral PLLs and fractional PLLs with synthesizer support.

## Important APIs/Data Structures
- Exports `cv1800_clk_ipll_ops` and `cv1800_clk_fpll_ops`.
- Uses `struct cv1800_clk_pll`, `struct cv1800_clk_pll_limit`, and `struct cv1800_clk_pll_synthesizer` from `clk-cv18xx-pll.h`.
- Key helpers:
  - `ipll_calc_rate()`, `ipll_find_rate()`, `ipll_set_rate()`
  - `fpll_calc_rate()`, `fpll_find_rate()`, `fpll_set_rate()`
  - `pll_get_mode_ctrl()` and mode-control restriction checks

## Control Flow
Integral PLL callbacks decode or search `pre_div`, `div`, and `post_div` combinations against hardware limits, then update the control register under a spinlock and poll for lock. Fractional PLL callbacks first check whether the synthesizer path is enabled; if not, they fall back to the integral path. In fractional mode they binary-search a synthesizer factor, choose the best valid divider tuple, program the synthesizer set register plus PLL control register, and then wait for lock. Parent selection toggles fractional mode by enabling or disabling the synthesizer bit.

## Dependencies
- Shared register and lock helpers from `clk-cv18xx-common.h`.
- Bitfield macros and clock object layout from `clk-cv18xx-pll.h`.
- Generic 64-bit math helpers from the kernel.

## Integration Points
- Used by static PLL declarations in `clk-cv1800.c`.
- Supplies rate calculation and reprogramming for core SoC PLL sources that feed most downstream clocks.

## Risks
- PLL-setting search is exhaustive and constraint-heavy; wrong limit tables or mode-control rules will still produce a result, but potentially an unsafe one.
- Lock polling warns rather than propagating a detailed failure condition, so bad hardware state may appear as a successful rate change.
- Fractional-mode behavior depends on side-band synthesizer registers and the `clk_half` bit, increasing coupling beyond the main PLL register.

## Test/Build Signals
- Build signal: linked into the aggregated CV1800 driver and exports the PLL `clk_ops`.
- Runtime signals come from rate recalc/lock behavior exercised through CCF APIs.
- No standalone test harness is present.
