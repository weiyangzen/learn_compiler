# Research: sources/linux/drivers/char/hw_random/cctrng.c

## Purpose
Implements the ARM CryptoCell TRNG backend with runtime PM, IRQ-driven entropy harvesting, an internal circular buffer, and multi-ROSC retry logic.

## Important APIs/data structures
- `struct cctrng_drvdata`: platform state, MMIO base, clock, `struct hwrng`, ROSC sampling ratios, circular data buffer, work items, `pending_hw`, and read spinlock.
- PM helpers: `cc_trng_pm_init()`, `cc_trng_pm_get()`, `cc_trng_pm_put_suspend()`, `cc_trng_pm_fini()`.
- Hardware sequencing: `cc_trng_hw_trigger()`, `cc_trng_enable_rnd_source()`, `cc_trng_change_rosc()`.
- IRQ/workflow: `cc_isr()`, `cc_trng_compwork_handler()`, `cc_trng_startwork_handler()`.
- Read path: `cctrng_read()`.

## Control flow
- Probe parses per-ROSC sampling ratios from DT, maps registers, requests a shared IRQ, initializes PM/work items, registers the hwrng, primes `pending_hw`, and triggers the first collection.
- Hardware completion raises a host interrupt; ISR masks RNG interrupts and schedules completion work.
- Completion work stops the source, inspects RNG status for FIPS/autocorrelation/watchdog/VN conditions, copies the 192-bit EHR block into the circular buffer, and either re-enables collection or rotates to the next ROSC.
- `cctrng_read()` tries to lock the circular buffer, copies available bytes out, and if enough space was freed schedules background refill work under runtime PM.
- Suspend/resume toggle CryptoCell power-down and reestablish host interrupt masking after reset completion.

## Dependencies
- `cctrng.h` register definitions, runtime PM, workqueues, IRQ core, circular-buffer helpers, FIPS notifications, and device-tree property `arm,rosc-ratio`.

## Integration points
- Registers with `devm_hwrng_register()` at quality 1024, making it a strong candidate for `rng-core` auto-selection.
- Tight coupling to runtime PM and shared interrupt routing means it coordinates with broader CryptoCell power/reset sequencing.

## Risks
- Considerable concurrency complexity: refill scheduling, PM references, IRQ/work handoff, and single-reader spinlock semantics.
- FIPS mode turns CRNG test failures into kernel panic.
- Entropy supply depends on correct DT sampling ratios; invalid ratios abort probe.

## Test/build signals
- Build-time `BUILD_BUG_ON()` checks enforce circular-buffer sizing assumptions.
- Runtime logs exist for PM errors, IRQ registration issues, ROSC/debug status, and final initialization.
- Successful operation is indicated by probe success and sustained buffered reads without repeated PM or ROSC failure logs.
