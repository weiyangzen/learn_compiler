# Research: sources/linux/drivers/soc/samsung/exynos-regulator-coupler.c

## Purpose
Registers an Exynos5800-specific regulator coupler that balances coupled regulator voltages while preserving current voltages when consumers have not yet applied constraints.

## Important APIs/Data Structures
- `regulator_get_optimal_voltage()` computes a regulator's target range under consumer constraints and max-spread limits.
- `exynos_coupler_balance_voltage()` iteratively chooses and applies the largest safe voltage adjustment among coupled regulators.
- `exynos_coupler` implements `attach_regulator` and `balance_voltage`.
- `exynos_coupler_init()` registers the coupler only on `samsung,exynos5800`.

## Control Flow
At `arch_initcall`, the driver checks machine compatibility and registers the coupler for Exynos5800. During balancing, it repeatedly asks each unfinished coupled regulator for an optimal voltage, chooses the largest nonzero delta that does not violate max-spread, sets that voltage, and marks regulators done when their target is final.

## Dependencies
Depends on regulator core internals exposed to couplers, OF machine compatibility, regulator constraints, coupled regulator descriptors, and suspend-state-aware voltage APIs.

## Integration Points
The coupler integrates with regulator core balancing for coupled rails on Exynos5800. It is selected by `CONFIG_EXYNOS_REGULATOR_COUPLER`.

## Risks
The code assumes regulator mutexes are already held and asserts that. Incorrect max-spread constraints can make balancing fail with `-EINVAL`. The `do while (n_coupled > 1)` loop relies on `best_rdev`/done-bit progress to exit.

## Test/Build Signals
Build with `CONFIG_EXYNOS_REGULATOR_COUPLER`. Runtime validation is successful coupler registration on Exynos5800 and stable voltage balancing without max-spread violations during OPP changes.
