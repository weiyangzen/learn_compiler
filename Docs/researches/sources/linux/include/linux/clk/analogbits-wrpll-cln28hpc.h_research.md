# Research: sources/linux/include/linux/clk/analogbits-wrpll-cln28hpc.h

## Purpose
This header describes configuration helpers for the Analog Bits Wide-Range PLL used by clock drivers that need to compute PLL parameters from a target rate.

## Important APIs/Data Structures
`struct wrpll_cfg` stores PLL fields such as divider selections, feedback mode flags, and fractional/integer parameters. Macros define divider limits, `DIVQ_VALUES`, flag bit positions, and masks for bypass, reset, internal feedback, and external feedback. Exported helpers are `wrpll_configure_for_rate()`, `wrpll_calc_max_lock_us()`, and `wrpll_calc_output_rate()`.

## Control Flow
A driver asks `wrpll_configure_for_rate()` to fill a `wrpll_cfg` for a target output rate and parent reference rate. It can calculate expected lock time from that configuration, then program hardware registers using the fields. The output-rate helper validates or reports the effective rate for a filled configuration.

## Dependencies
The file uses Linux integer types and `BIT()` via kernel headers included elsewhere by consumers. It is a declaration-only interface and does not include hardware register definitions.

## Integration Points
It is intended for PLL-specific clock providers that integrate with the common clock framework through `clk_ops` rate calculation and rate programming callbacks.

## Risks
Incorrect parent-rate units or unvalidated computed fields can cause the hardware PLL to fail lock. The flag fields represent electrical modes, so bypass/reset/feedback confusion has direct clock-tree effects.

## Test/Build Signals
Build failures would show missing implementations of the declared helpers. Runtime validation should compare requested rate, computed `wrpll_cfg`, lock wait, and `wrpll_calc_output_rate()` result.
