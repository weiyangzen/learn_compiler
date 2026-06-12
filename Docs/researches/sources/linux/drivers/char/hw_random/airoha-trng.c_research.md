# Research: sources/linux/drivers/char/hw_random/airoha-trng.c

## Purpose
Implements the Airoha EN7581 true RNG backend using raw-data mode, startup health-test interrupts, and the generic hwrng core.

## Important APIs/data structures
- `struct airoha_trng { base, rng, dev, rng_op_done }`.
- IRQ helpers `airoha_trng_irq_mask()` / `airoha_trng_irq_unmask()`.
- Lifecycle hooks `airoha_trng_init()`, `airoha_trng_cleanup()`, `airoha_trng_read()`.
- Probe/IRQ: `airoha_trng_probe()`, `airoha_trng_irq()`.

## Control flow
- Probe maps registers, requests an IRQ, enables reset-startup interrupts, selects raw-data output, puts the block into software reset, and registers the hwrng.
- `init()` enables RNG hardware, releases software reset, waits for the startup health-check interrupt, validates health-test status bits, then polls readiness counters.
- `read()` waits for `RAW_DATA_VALID` and returns one 32-bit sample from `TRNG_RAW_DATA_OUT`.
- `cleanup()` disables RNG enable and reasserts software reset.

## Dependencies
- Platform driver model, MMIO polling, IRQ completions, and the hwrng core.
- Device tree match `airoha,en7581-trng`.

## Integration points
- Registers through `devm_hwrng_register()` with quality 900.
- Uses an interrupt only for startup-health completion; steady-state reads are polling-based.

## Risks
- Startup depends on a health-check interrupt; missing IRQ wiring prevents initialization.
- Driver returns raw data mode intentionally, so post-processing is delegated elsewhere.
- Read path only returns 4 bytes per call and logs on timeout.

## Test/build signals
- Build signal: simple OF platform driver.
- Runtime signals: explicit errors for health-check timeout/failure and IP-ready timeout.
- Successful registration implies startup tests and readiness counters passed.
