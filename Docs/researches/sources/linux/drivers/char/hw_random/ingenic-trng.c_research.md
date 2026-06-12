# Research: sources/linux/drivers/char/hw_random/ingenic-trng.c

## Purpose
Implements the true-RNG backend for Ingenic DTRNG hardware with a dedicated enable bit and ready flag.

## Important APIs/data structures
- `struct ingenic_trng { base, rng }`.
- Lifecycle hooks `ingenic_trng_init()` and `ingenic_trng_cleanup()`.
- Read callback `ingenic_trng_read()`.
- Probe path obtains an enabled clock and registers the backend.

## Control flow
- Probe allocates state, maps MMIO, enables the device clock, wires up callbacks, and registers the hwrng.
- `init()` sets `CFG_GEN_EN`.
- `read()` polls `STATUS_RANDOM_RDY` with a 1 ms timeout window, then reads a single 32-bit word.
- `cleanup()` clears the enable bit.

## Dependencies
- Platform MMIO access, polling, clock framework, OF matching, and `devm_hwrng_register()`.

## Integration points
- Exposes a minimal true-RNG backend through the generic hwrng core.

## Risks
- Read path only returns one word and logs timeouts globally via `pr_err()`.
- There is no custom PM handling, so clock lifetime relies on devm-enabled setup semantics.

## Test/build signals
- Probe failures identify mapping, clock-enable, or registration problems.
- Validation is successful probe and reliable `STATUS_RANDOM_RDY` polling under load.
