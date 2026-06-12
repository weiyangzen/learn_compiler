# Research: sources/linux/drivers/clk/mmp/pwr-island.c

## Purpose
- Implements generic PM-domain support for MMP power islands, wrapping APMU power, isolation, reset, and clock-enable sequences in `generic_pm_domain`.

## Important APIs/Data Structures
- `struct mmp_pm_domain` extends `generic_pm_domain` with register address, bit definitions, flags, and optional locking.
- `mmp_pm_domain_register()` allocates the domain object, fills callbacks, and calls `pm_genpd_init()`.

## Control Flow
- `mmp_pm_domain_power_on()` sets the power bit, clears isolation by setting bit `0x100`, optionally pulses reset and clock-enable bits, and restores the post-power-on state.
- `mmp_pm_domain_power_off()` clears the power and isolation bits unless `MMP_PM_DOMAIN_NO_DISABLE` suppresses shutdown.
- Both transitions operate under an optional spinlock.

## Dependencies
- Depends on the generic PM domain framework plus shared flag declarations in `clk.h`.

## Integration Points
- Called by SoC clock init files such as `clk-of-mmp2.c` to publish power domains with `of_genpd_add_provider_onecell()`.

## Risks
- The hardcoded isolation bit `0x100` is generic within this helper, so using it with mismatched hardware would break power sequencing.
- The helper assumes reset/clock pulsing semantics are synchronous and do not require status polling.

## Test/Build Signals
- Build signal: reusable support object, not a standalone driver.
- Runtime signal: allocation failure returns `ERR_PTR(-ENOMEM)`; otherwise there is little explicit diagnostics on bad hardware behavior.
