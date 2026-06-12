# Research: sources/linux/drivers/char/hw_random/mtk-rng.c

## Purpose
Implements the MediaTek RNG backend with runtime PM autosuspend and optional init/cleanup hooks for non-PM builds.

## Important APIs/data structures
- `struct mtk_rng { base, clk, rng, dev }`.
- Lifecycle hooks `mtk_rng_init()` and `mtk_rng_cleanup()`.
- Ready helper `mtk_rng_wait_ready()`.
- Read callback `mtk_rng_read()`.
- Runtime PM hooks `mtk_rng_runtime_suspend()` / `resume()`.

## Control flow
- Probe allocates state, gets the `"rng"` clock, maps MMIO, sets quality 900, registers the hwrng, and enables runtime PM autosuspend.
- `init()` enables the clock and sets `RNG_EN`; `cleanup()` clears `RNG_EN` and disables the clock.
- `read()` runtime-resumes the device, loops over 32-bit reads while `RNG_READY` is set or becomes set after polling, then autosuspends.
- In PM-enabled builds, runtime suspend/resume call the same cleanup/init hooks.

## Dependencies
- Clock framework, runtime PM, MMIO polling, OF matching, and `devm_hwrng_register()`.

## Integration points
- Runtime PM is the dominant integration point with the SoC power tree.
- Quality 900 makes it likely to outrank weaker pseudo-RNG backends in `rng-core`.

## Risks
- `pm_runtime_get_sync()` return value is ignored in the read path.
- If readiness never arrives, blocking callers get `-EIO` only after a short poll timeout.

## Test/build signals
- Probe logs missing clock, registration failure, and successful registration.
- Validation is successful autosuspend/resume plus repeated word reads on supported SoCs.
