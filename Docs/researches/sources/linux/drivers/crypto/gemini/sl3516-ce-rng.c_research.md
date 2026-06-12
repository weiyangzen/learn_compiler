# Research: sources/linux/drivers/crypto/gemini/sl3516-ce-rng.c

## Purpose
This file exposes the SL3516 crypto engine's random-number register through the Linux hw_random subsystem. It is a thin frontend layered on top of the shared core driver and runtime PM machinery.

## Important APIs/Data Structures
- `sl3516_ce_rng_read()`: reads 32-bit words from `IPSEC_RAND_NUM_REG` until the caller buffer is filled.
- `sl3516_ce_rng_register()` / `sl3516_ce_rng_unregister()`: register and unregister the `struct hwrng` embedded in `struct sl3516_ce_dev`.
- `struct sl3516_ce_dev.trng`: the hw_random object configured here, owned by the core driver.

## Control Flow
- Core probe calls `sl3516_ce_rng_register()` after skcipher registration succeeds.
- Registration sets the name, read callback, and quality value, then calls `hwrng_register()`.
- On each read, the code resolves `sl3516_ce_dev` from the embedded `struct hwrng`, increments optional debug counters, runtime-resumes the device, reads one hardware word at a time until `max` bytes are satisfied, and runtime-puts the device again.
- Core remove calls `sl3516_ce_rng_unregister()`.

## Dependencies
- Depends on `sl3516-ce.h` for `struct sl3516_ce_dev` and register offsets.
- Uses Linux runtime PM and `linux/hw_random.h`.
- Relies on the core file to provide a live MMIO mapping and valid runtime PM lifecycle.

## Integration Points
- Shares the same hardware block, power management, and statistics structure as the skcipher offload path.
- Registers with the hw_random subsystem rather than the crypto RNG API, so it serves a different kernel consumer surface than `exynos-rng.c`.

## Risks
- The read loop assumes `max` is satisfiable in 4-byte chunks; callers requesting non-word-multiple sizes still get word stepping through the provided buffer.
- There is no readiness polling or error status check around `IPSEC_RAND_NUM_REG`; the code assumes each read returns valid random data immediately.
- Availability depends on runtime PM and the core probe sequence being correct.

## Test/Build Signals
- Build signal: `hwrng_register()` must link successfully with the core driver module.
- Runtime signal: registration failures are logged by the core path, and optional debug counters track request/byte totals.
- No self-test exists in this file; basic health is whether hw_random registration succeeds and reads return data without PM errors.
