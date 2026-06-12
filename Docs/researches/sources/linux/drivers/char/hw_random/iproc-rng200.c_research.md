# Research: sources/linux/drivers/char/hw_random/iproc-rng200.c

## Purpose
Implements the Broadcom iProc/STB RNG200 backend with FIFO reads and in-read recovery from hardware failure or lockout interrupts.

## Important APIs/data structures
- `struct iproc_rng200_dev { rng, base }`.
- Control/recovery helpers `iproc_rng200_enable_set()` and `iproc_rng200_restart()`.
- Main callback `iproc_rng200_read()`.
- PM hooks `iproc_rng200_suspend()` / `resume()`.

## Control flow
- Probe maps MMIO, fills hwrng callbacks, and registers the device.
- `init()` just enables the RNG block; `cleanup()` disables it.
- `read()` loops until the caller buffer is filled or an idle timeout expires. It first inspects interrupt status for master-fail or NIST-fail conditions, performs at most one reset per read call, then drains FIFO data words or sleeps briefly while waiting.
- Sleep/resume simply call the same init/cleanup helpers.

## Dependencies
- Platform MMIO, OF matching, system sleep PM hooks, and `devm_hwrng_register()`.

## Integration points
- Error recovery is entirely local to the backend and transparent to `rng-core`.
- Compatible strings cover multiple Broadcom STB/iProc derivatives.

## Risks
- Read path can return short data after one recovery attempt or one-second idle timeout.
- Health handling is coarse and tied to interrupt-status bits rather than dedicated diagnostic structures.
- Uses direct buffer pointer arithmetic and partial-word memcpy for tail fragments.

## Test/build signals
- Logs mapping or registration failures and reports successful registration.
- Validation is successful probe plus continued reads across transient injected failure bits.
