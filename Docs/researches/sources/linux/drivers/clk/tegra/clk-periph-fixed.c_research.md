# Research: sources/linux/drivers/clk/tegra/clk-periph-fixed.c

## Purpose
Implements fixed-ratio Tegra peripheral clocks that still have normal peripheral gate enable/disable state in the CAR register banks.

## Important APIs/data structures
- `struct tegra_clk_periph_fixed`: fixed multiplier/divider metadata plus gate-bank information.
- `tegra_clk_periph_fixed_is_enabled()`: checks both enable and reset bits.
- `tegra_clk_periph_fixed_enable()/disable()`: write enable set/clear registers.
- `tegra_clk_periph_fixed_recalc_rate()`: applies `mul/div` to the parent rate.
- `tegra_clk_register_periph_fixed()`: exported constructor.

## Control flow
Registration resolves the peripheral register bank using the clock number, allocates the fixed clock structure, fills its ratio and CAR metadata, attaches `tegra_clk_periph_fixed_ops`, and registers the clock. Runtime behavior is simple: enable and disable use the banked set/clear registers, `is_enabled()` checks both gate and reset state, and `recalc_rate()` computes a pure fixed-factor transform.

## Dependencies
- Shared Tegra peripheral-bank helpers from `clk.h`.
- CCF core APIs.
- MMIO access to Tegra CAR register banks.

## Integration points
- Used by Tegra SoC clock-description files for clocks that have fixed ratios but still behave like CAR peripherals.
- Depends on `get_reg_bank(num)` to map a logical clock number to the correct enable/reset bank registers.

## Risks
- If the clock number is wrong, both gating and rate reporting target the wrong hardware bank.
- No custom locking is used; correctness depends on the CAR set/clear register model being race-safe enough for these operations.

## Test/build signals
- Built as part of the common Tegra clock core.
- Practical validation is correct fixed-rate reporting and expected gate behavior for the associated peripheral.
