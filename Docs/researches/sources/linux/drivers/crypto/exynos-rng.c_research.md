# Research: sources/linux/drivers/crypto/exynos-rng.c

## Purpose
This file implements a Linux crypto RNG driver for Samsung Exynos PRNG hardware. It exposes the device as the `stdrng` crypto RNG, handles hardware seeding and output polling, and preserves enough seed state across suspend/resume to avoid restarting from an old seed.

## Important APIs/Data Structures
- `struct exynos_rng_dev`: device state containing MMIO base, clock, lock, PRNG type, saved seed data, and reseed accounting.
- `struct exynos_rng_ctx`: per-transform crypto context holding a pointer to the singleton device.
- `exynos_rng_set_seed()`: writes seed words to hardware and updates reseed accounting.
- `exynos_rng_get_random()`: starts generation, polls the done bit, clears status, and copies up to 20 bytes from output registers.
- `exynos_rng_reseed()`: periodically reseeds the engine from its own output after time or byte thresholds.
- Crypto API entry points: `exynos_rng_generate()`, `exynos_rng_seed()`, and `exynos_rng_kcapi_init()`.
- Platform lifecycle hooks: `exynos_rng_probe()`, `exynos_rng_remove()`, `exynos_rng_suspend()`, and `exynos_rng_resume()`.
- `struct rng_alg exynos_rng_alg`: registered as `cra_name = "stdrng"` and `cra_driver_name = "exynos_rng"`.

## Control Flow
- Probe rejects multiple device instances by checking the global `exynos_rng_dev`, allocates state, resolves the matched PRNG type from DT data, maps registers, acquires the `secss` clock, and registers the crypto RNG algorithm.
- `exynos_rng_generate()` enables the clock, locks the device, repeatedly calls `exynos_rng_get_random()` until the caller buffer is full, triggers `exynos_rng_reseed()` between chunks, then unlocks and disables the clock.
- `exynos_rng_seed()` similarly gates the clock and lock around `exynos_rng_set_seed()`.
- The hardware generation path differs slightly by SoC type: Exynos4 uses `EXYNOS_RNG_CONTROL_START`, while Exynos5 uses `EXYNOS_RNG_GEN_PRNG` in `SEED_CONF`.
- Suspend, if the device has been seeded before, enables the clock and captures fresh random bytes into `seed_save`; resume replays that saved seed back into the engine.

## Dependencies
- Uses Linux platform driver, clock, mutex, PM, DT matching, and MMIO APIs.
- Integrates with `crypto/internal/rng.h` and the kernel crypto RNG registration APIs.
- Depends on hardware-specific register layout and on two compatible strings: `samsung,exynos4-rng` and `samsung,exynos5250-prng`.

## Integration Points
- Exposes the hardware PRNG through the Linux crypto API rather than the hw_random subsystem.
- Uses a singleton global device pointer so all crypto transforms target the same hardware instance.
- Power management integration preserves seed continuity across system suspend/resume.

## Risks
- The singleton `exynos_rng_dev` design prevents multiple hardware instances from coexisting.
- Output completion uses polling with a fixed retry budget; under abnormal hardware behavior this can return `-ETIMEDOUT`.
- Reseeding from generated output is intentional for backtracking resistance, but it means generation and reseed policy are tightly coupled to device lock timing and clock management.
- `exynos_rng_set_seed()` requires at least the full hardware seed size after alignment; short seed inputs fail.

## Test/Build Signals
- Build signal: platform-driver registration plus `crypto_register_rng()` must succeed for the driver to become usable.
- Runtime signal: probe logs clock/registration failures; suspend logs the number of bytes saved for reseeding on resume.
- No explicit self-test exists in the file; health is inferred from successful registration, absence of timeout warnings, and working `generate`/`seed` calls.
