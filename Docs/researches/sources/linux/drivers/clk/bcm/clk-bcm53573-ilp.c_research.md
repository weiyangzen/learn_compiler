# Research: sources/linux/drivers/clk/bcm/clk-bcm53573-ilp.c

## Purpose
This file implements the BCM53573 ILP clock provider, a very early clock source used by architecture code before the normal device model is available. It also includes runtime measurement logic to derive the ILP rate from PMU ratio registers.

## Important APIs/data structures
- `struct bcm53573_ilp`: small private object containing the `clk_hw` and PMU regmap.
- Clock ops `bcm53573_ilp_enable()`, `bcm53573_ilp_disable()`, and `bcm53573_ilp_recalc_rate()`.
- `bcm53573_ilp_init()`: the `CLK_OF_DECLARE()` initialization entry point.
- PMU register constants `PMU_XTAL_FREQ_RATIO` and `PMU_SLOW_CLK_PERIOD` plus their control bit definitions.

## Control flow
Early init allocates the private state, resolves the parent clock name, acquires the parent node's syscon regmap, registers the clock, and publishes a simple provider. Enabling and disabling the clock write the PMU's slow-clock period registers. `recalc_rate()` temporarily enables PMU measurement, samples the changing ratio register until it has enough distinct values or times out, averages the observed ratios, disables measurement again, and computes the ILP rate relative to the parent crystal.

## Dependencies
- Common clock framework registration APIs.
- Syscon/regmap access to the PMU block.
- DT parent clock wiring and the `brcm,bcm53573-ilp` compatible.
- Early clock registration through `CLK_OF_DECLARE()`.

## Integration points
- Intended for use before ordinary platform devices are available, which is why it bypasses the device model and uses early OF registration.
- Depends on its DT parent node being a syscon provider.
- Supplies a measured low-power clock rather than a hard-coded fixed rate.

## Risks
- The rate calculation depends on hardware measurement values changing as expected; repeated identical samples trigger a fallback path that reduces precision.
- The enable and disable paths write raw PMU values, so undocumented PMU changes would directly affect behavior.
- Failure at early init time leaves only a log message, which can be easy to miss during bring-up.

## Test/build signals
- Build signal: the file must compile against both common-clock and syscon/regmap interfaces.
- Boot signal: architecture code that relies on the ILP clock should be able to resolve it before the normal driver core is up.
- Functional signal: repeated `recalc_rate()` calls should converge on a stable value relative to the parent crystal and the PMU ratio register.
