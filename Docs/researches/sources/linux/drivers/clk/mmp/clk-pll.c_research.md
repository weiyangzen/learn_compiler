# Research: sources/linux/drivers/clk/mmp/clk-pll.c

## Purpose
- Provides read-only PLL clock registration and rate calculation helpers for MMP-family SoCs, including separate MMP2 and MMP3 formulas.

## Important APIs/Data Structures
- `struct mmp_clk_pll` stores enable-register metadata, optional rate register metadata, default fallback rate, and MMP3 post-divider details.
- `mmp_clk_pll_is_enabled()` checks whether software control enables the PLL or whether a default-rate fallback should be assumed.
- `mmp_register_pll_clks()` batch-registers PLLs from `struct mmp_param_pll_clk` descriptor arrays.

## Control Flow
- `mmp_clk_pll_recalc_rate()` first checks enable bits. If disabled, it returns `default_rate`.
- For MMP3-style PLLs with `postdiv_reg`, the code derives output from `input_rate`, `fbdiv`, `refdiv`, and a lookup table of postdiv values.
- For MMP2-style PLLs, it derives the reference input from encoded `refdiv` values and applies the older formula.

## Dependencies
- Uses shared descriptor types from `clk.h`.
- Depends on the common clock framework and MMIO helpers.

## Integration Points
- Called by SoC clock setup files to publish root PLL clocks before factor, gate, and peripheral clock registration.

## Risks
- The MMP2 path treats unexpected `refdiv` values as errors and returns `0` rate, which can cascade into downstream rate issues.
- This helper exposes no `set_rate`; changing PLL programming must happen elsewhere or not at all.

## Test/Build Signals
- Build signal: helper object linked into MMP clock support.
- Runtime signal: logs `bad refdiv` for unrecognized hardware encodings and per-clock registration failures from `mmp_register_pll_clks()`.
