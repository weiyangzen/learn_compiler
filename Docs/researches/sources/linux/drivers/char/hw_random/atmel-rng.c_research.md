# Research: sources/linux/drivers/char/hw_random/atmel-rng.c

## Purpose
Implements the Atmel/Microchip TRNG backend with optional half-rate mode, runtime PM, and one-word polling reads.

## Important APIs/data structures
- `struct atmel_trng_data { has_half_rate }` differentiates SoC variants.
- `struct atmel_trng { clk, base, rng, dev, has_half_rate }`.
- Helpers: `atmel_trng_wait_ready()`, `atmel_trng_init()`, `atmel_trng_cleanup()`, `atmel_trng_read()`.
- PM hooks: `atmel_trng_runtime_suspend()` / `resume()`.

## Control flow
- Probe maps MMIO, gets the clock, derives variant data from OF match, enables runtime PM, and registers the hwrng.
- `atmel_trng_init()` enables the clock, optionally enables `TRNG_HALFR` when the peripheral clock exceeds 100 MHz on supported SoCs, then writes the magic key plus enable bit.
- `read()` runtime-resumes the device, waits for `DATRDY`, reads one 32-bit word, rereads `TRNG_ISR` to avoid reusing a stale-ready edge, then autosuspends.
- Cleanup disables generation by writing only the key and turns off the clock.

## Dependencies
- Platform MMIO access, runtime PM, device-tree match data, and clock framework.
- `devm_hwrng_register()` for integration with `rng-core`.

## Integration points
- OF compatibles distinguish `at91sam9g45` from `sam9x60`.
- Runtime PM is the main integration with the SoC power domain/clock tree.

## Risks
- Read path only returns 4 bytes per successful transaction.
- Clock rate assumptions drive the half-rate decision and could be wrong on misdescribed platforms.
- Remove path calls `atmel_trng_cleanup()` directly, so it assumes the clock/device can still be accessed.

## Test/build signals
- Build signal: PM-aware platform driver with system and runtime sleep ops.
- Runtime failures show up as PM get errors or missing data-ready timeouts.
- Successful probe plus repeatable `/dev/hwrng` reads indicate both clocking and PM sequencing are correct.
