# Research: sources/linux/drivers/clk/x86/clk-cgu-pll.c

## Purpose
This file implements MaxLinear LGM CGU PLL clocks, including rate calculation from register fields and simple enable/disable control.

## Important APIs/Data Structures
- `struct lgm_clk_pll` is defined in `clk-cgu.h` and wrapped by `to_lgm_clk_pll()`.
- `lgm_pll_calc_rate()` computes `rate = (prate * mult + fractional_part) / div`.
- `lgm_pll_recalc_rate()` reads multiplier, divider, and fraction fields from the PLL registers.
- `lgm_pll_enable()/disable()` toggle the enable bit and poll for lock via `regmap_read_poll_timeout_atomic()`.
- `lgm_clk_register_plls()` bulk-registers a SoC-provided PLL list.

## Control Flow
- SoC code calls `lgm_clk_register_plls()` with an array of `lgm_pll_clk_data`.
- Each entry becomes a `clk_hw` with `recalc_rate`, `is_enabled`, `enable`, and `disable` ops.
- `TYPE_LJPLL` multiplies the divider by 4 during rate reconstruction to account for that PLL subtype’s encoding.

## Dependencies
- Depends on regmap-backed CGU access helpers from `clk-cgu.h`, common clock framework, and polling helpers.

## Integration Points
- `clk-lgm.c` provides the concrete PLL list and stores the resulting hardware clocks in the provider array.

## Risks
- There is no rate-setting support here; rates are read-only from the framework perspective.
- Lock polling checks the same register bit used for enable status, so semantics rely on hardware behavior matching that assumption.

## Test/Build Signals
- Build success requires `CONFIG_CLK_LGM_CGU`.
- Runtime signals are correct rate reporting and stable PLL enable sequencing during probe or consumer use.
