# Research: sources/linux/drivers/clk/actions/owl-pll.c

## Purpose
Implements Owl PLL clocks, supporting three models: table-based discrete PLLs, computed multiplier-based PLLs, and fixed-frequency PLLs with no programmable width.

## Important APIs/Data Structures
- Internal helpers: `owl_pll_calculate_mul()`, `_get_table_rate()`, `_get_pll_table()`, `owl_pll_set()`.
- CCF hooks: `owl_pll_determine_rate()`, `owl_pll_recalc_rate()`, `owl_pll_is_enabled()`, `owl_pll_enable()`, `owl_pll_disable()`, `owl_pll_set_rate()`.
- Exported `owl_pll_ops`.

## Control Flow
Determine-rate first checks whether the PLL uses a lookup table; if so it chooses the nearest supported entry not exceeding the requested rate. If `width == 0`, the PLL is treated as fixed frequency and returns `bfreq`. Otherwise it computes a multiplier from the desired rate and clamps it to `min_mul`/`max_mul`. Recalc mirrors that logic by reading register fields and converting them back into rates. Enable/disable toggle the enable bit. Set-rate writes the chosen table value or multiplier field, then waits `udelay(pll_hw->delay)` for stabilization.

## Dependencies
- Regmap for field access.
- Delay helpers `udelay`.
- Metadata from `owl-pll.h`.

## Integration Points
- SoC files use the macros from `owl-pll.h` to declare the major CMU root PLLs.
- Composite and peripheral clocks derive from the PLL outputs modeled here.

## Risks
- `owl_pll_set_rate()` clears the register with `reg &= ~mul_mask(pll_hw)` instead of shifting the mask, which can clear the wrong bits when `shift != 0`.
- Regmap errors are ignored on read/write.
- The table-selection helper prefers the last table entry below the request, so unsupported exact rates silently degrade downward.

## Test/Build Signals
- Build signal is successful use of PLL macros in all Owl SoC files.
- Runtime signals include correct root-clock rates, enable state, and post-programming stabilization delays.
