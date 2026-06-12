# Research: sources/linux/drivers/clk/actions/owl-divider.c

## Purpose
Implements table-backed and bitfield-backed divider clocks for the Owl CMU register model.

## Important APIs/Data Structures
- `owl_divider_determine_rate()`.
- `owl_divider_helper_recalc_rate()`.
- `owl_divider_helper_set_rate()`.
- `owl_divider_recalc_rate()`, `owl_divider_set_rate()`.
- Exported `owl_divider_ops`.

## Control Flow
The determine-rate path delegates to the generic `divider_determine_rate()` helper using the divider metadata stored in `struct owl_divider_hw`. Recalc reads the register through regmap, extracts the divider field via shift/width, and delegates to `divider_recalc_rate()`. Set-rate computes the encoded divider value via `divider_get_val()`, clears the existing field in the target register, writes the new encoding, and returns success.

## Dependencies
- Common clock framework divider helpers.
- Regmap read/write access from `owl_clk_common->regmap`.
- Metadata defined in `owl-divider.h`.

## Integration Points
- Used directly for simple divider clocks and indirectly through composite clocks.
- SoC files instantiate these clocks for buses and reference outputs such as AHB/APB or RMII-related clocks.
- The helper APIs are reused by `owl-composite.c`.

## Risks
- `owl_divider_helper_set_rate()` ignores the divider's stored `div_flags` when calling `divider_get_val()` and passes `0`, which could diverge from recalc/determine semantics for nontrivial tables or flags.
- Regmap read/write return codes are ignored, so bus errors would not propagate.
- No explicit bounds check exists for computed `val` beyond what CCF helper returns.

## Test/Build Signals
- Build signal is linkage with generic divider helpers and SoC-instantiated divider definitions.
- Runtime signals include correct rate reporting after register programming and stable clock-tree registration.
