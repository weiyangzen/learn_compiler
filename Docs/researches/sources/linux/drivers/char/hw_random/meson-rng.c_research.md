# Research: sources/linux/drivers/char/hw_random/meson-rng.c

## Purpose
Implements Amlogic Meson RNG backends for both the older direct-read block and the Meson S4 variant that requires status sequencing.

## Important APIs/data structures
- `struct meson_rng_priv { read }` supplies per-variant read behavior.
- `struct meson_rng_data { base, rng, dev }`.
- Read implementations `meson_rng_read()` and `meson_s4_rng_read()`.
- Poll helper `meson_rng_wait_status()`.

## Control flow
- Probe maps MMIO, obtains optional `"core"` clock, selects variant-private read logic from OF match data, and registers the hwrng.
- Legacy Meson read simply returns one 32-bit value from `RNG_DATA`.
- Meson S4 read sets the seed-ready status bit, waits for it to clear, then waits for `RUN_BIT` to clear before reading `RNG_S4_DATA`.

## Dependencies
- OF match data, optional clock enable, MMIO polling, and `devm_hwrng_register()`.

## Integration points
- Variant selection happens entirely through `device_get_match_data()`.
- Uses only the generic hwrng read contract; no custom init/cleanup or PM.

## Risks
- S4 read path is sensitive to status semantics and returns `-EBUSY` on stalled transitions.
- Neither variant advertises an entropy quality override.

## Test/build signals
- Probe failures identify missing match data, mapping problems, or optional clock-enable issues.
- Runtime errors exist only on the S4 path when seed readiness or run completion stalls.
