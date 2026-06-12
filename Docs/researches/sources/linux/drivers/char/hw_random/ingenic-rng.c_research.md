# Research: sources/linux/drivers/char/hw_random/ingenic-rng.c

## Purpose
Implements the pseudo-random/entropy generator backend for Ingenic SoCs, with variant-specific readiness handling.

## Important APIs/data structures
- `enum ingenic_rng_version { ID_JZ4780, ID_X1000 }`.
- `struct ingenic_rng { version, base, rng }`.
- Callbacks `ingenic_rng_init()`, `ingenic_rng_cleanup()`, `ingenic_rng_read()`.

## Control flow
- Probe maps registers, selects the variant from OF match data, fills the hwrng callbacks, registers it with `hwrng_register()`, and stores driver data.
- `init()` enables the engine by writing `ERNG_ENABLE`.
- `read()` either polls `ERNG_READY` on newer X1000-class hardware or delays 20 microseconds on older JZ4780-class hardware to avoid bit-shifted consecutive samples, then reads one 32-bit word.
- `remove()` unregisters the hwrng and disables the engine.

## Dependencies
- Platform MMIO, OF match data, polling helpers, and the non-devm hwrng core API.

## Integration points
- OF compatibles map directly to the readiness behavior differences.
- Because it uses `hwrng_register()` instead of devm, remove must explicitly unregister.

## Risks
- Old-hardware path relies on a fixed delay rather than explicit readiness signaling.
- Error logging goes through `pr_err()` and does not include device context in every path.

## Test/build signals
- Runtime logs flag register-map or registration failures and data-ready timeouts.
- Validation is successful registration plus stable repeated reads on both supported variants.
