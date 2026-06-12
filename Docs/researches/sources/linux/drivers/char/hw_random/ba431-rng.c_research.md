# Research: sources/linux/drivers/char/hw_random/ba431-rng.c

## Purpose
Provides a TRNG backend for Silex Insight BA431 IP, including error-state detection and deferred reset recovery.

## Important APIs/data structures
- `enum ba431_state` models hardware states from reset through error.
- `struct ba431_trng { dev, base, rng, reset_pending, reset_work }`.
- Core helpers: `ba431_trng_get_state()`, `ba431_trng_is_in_error()`, `ba431_trng_reset()`.
- Read/recovery path: `ba431_trng_read()`, `ba431_trng_schedule_reset()`, `ba431_trng_reset_work()`.

## Control flow
- Probe maps registers, initializes reset work, binds init/cleanup/read callbacks, and registers the hwrng.
- `init()` issues a soft reset followed by enable, then polls until the hardware leaves invalid/error states.
- `read()` checks FIFO level, drains FIFO words into the caller buffer, and continuously rechecks the state machine; any error schedules asynchronous reset recovery.
- `cleanup()` disables the block and cancels pending reset work.

## Dependencies
- MMIO register access, poll helpers, workqueues, and the hwrng core.
- Device tree compatible `silex-insight,ba431-rng`.

## Integration points
- Uses background work rather than blocking the read path for recovery.
- Registered through `devm_hwrng_register()` with no custom quality override.

## Risks
- Byte-count bookkeeping uses `n *= sizeof(data)`, which scales by pointer size rather than word size and may misreport read length on 64-bit builds.
- Error recovery is best-effort and asynchronous, so callers can see short reads during resets.
- Health evaluation is limited to state-machine inspection, not richer statistical reporting.

## Test/build signals
- Runtime logs show reset completion, reset failures, and successful registration.
- The clearest validation path is successful reset, followed by steady FIFO draining without repeated reset scheduling.
