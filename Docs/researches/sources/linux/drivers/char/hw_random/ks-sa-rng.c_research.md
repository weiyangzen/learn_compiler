# Research: sources/linux/drivers/char/hw_random/ks-sa-rng.c

## Purpose
Implements the Keystone Security Accelerator TRNG backend, modeling startup/refill delays from clock rate and using the legacy `data_present`/`data_read` interface.

## Important APIs/data structures
- `struct trng_regs` overlays the hardware register block.
- `struct ks_sa_rng { rng, clk, regmap_cfg, reg_rng, ready_ts, refill_delay_ns }`.
- Delay calculators `cycles_to_ns()`, `startup_delay_ns()`, `refill_delay_ns()`.
- Lifecycle hooks `ks_sa_rng_init()`, `ks_sa_rng_cleanup()`, `ks_sa_rng_data_present()`, `ks_sa_rng_data_read()`.

## Control flow
- Probe allocates state, maps the TRNG block, resolves the `ti,syscon-sa-cfg` regmap, enables the functional clock, powers up the device via runtime PM, and registers the hwrng.
- `init()` enables the TRNG in the SA syscon, programs startup/refill/sample parameters, disables TRNG interrupts, enables the block, and computes the first expected ready timestamp.
- `data_present()` sleeps until the modeled ready time if needed, then polls the status-ready bit a bounded number of times.
- `data_read()` returns two 32-bit words, acknowledges readiness, and advances `ready_ts` by the modeled refill delay.
- Remove only drops runtime PM state; cleanup handles register disable when the core deselects/unregisters the RNG.

## Dependencies
- Runtime PM, regmap/syscon, clock framework, OF phandle lookup, and the hwrng core.

## Integration points
- Uses both a dedicated TRNG register block and a shared syscon control register.
- Delay modeling is tightly coupled to the clock rate returned by the common clock framework.

## Risks
- Probe takes a runtime PM reference and never puts it until remove, so the power domain stays active for the device lifetime.
- Delay formulas assume hardware timing constants are correct for all supported variants.
- Read granularity is fixed at 64 bits.

## Test/build signals
- Probe errors clearly identify syscon lookup, clock, or power-domain failures.
- Successful validation is initialization followed by periodic 64-bit reads that respect refill timing without false empty polls.
