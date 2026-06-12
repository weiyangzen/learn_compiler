# Research: sources/linux/drivers/char/hw_random/jh7110-trng.c

## Purpose
Implements the StarFive JH7110 TRNG backend with interrupt-driven command completion, configurable auto-reseed parameters, and runtime PM.

## Important APIs/data structures
- `struct starfive_trng { dev, base, hclk, ahb, rst, rng, random_done, reseed_done, mode, mission, reseed, write_lock }`.
- Module params `autoreq` and `autoage`.
- Command helpers `starfive_trng_wait_idle()`, `starfive_trng_cmd()`, `starfive_trng_irq_mask_clear()`.
- Lifecycle/read hooks `starfive_trng_init()`, `starfive_trng_cleanup()`, `starfive_trng_read()`.
- IRQ handler `starfive_trng_irq()`.

## Control flow
- Probe maps registers, requests IRQ, gets clocks/reset, enables clocks, deasserts reset, initializes runtime PM, and registers the hwrng.
- `init()` programs auto-age/request thresholds, clears pending status, enables all interrupts, sets 128- or 256-bit mode, and issues a reseed command.
- Reads runtime-resume the block, optionally wait for idle, issue a generate-random command, copy 16 or 32 bytes from the RAND registers depending on mode, then autosuspend.
- IRQ completion distinguishes random-ready, seed-done, and lockup events; lockup automatically triggers reseed.
- Cleanup clears control, asserts reset, and disables both clocks.

## Dependencies
- Platform MMIO, IRQ completions, runtime PM, reset/clock frameworks, and `devm_hwrng_register()`.

## Integration points
- Runtime PM controls clock gating around each read.
- Module parameters expose host-controlled automatic reseed policy.

## Risks
- Read path has PM reference leaks on early timeout/error returns before `pm_runtime_put_sync_autosuspend()`.
- Command completion depends on working IRQ delivery.
- Driver keeps `mission` and `reseed` fields but does not currently use them in the runtime flow.

## Test/build signals
- Probe failures identify IRQ, clock, reset, or registration issues.
- Runtime timeouts on reseed or random generation are explicit `-ETIMEDOUT` signals.
- Successful validation is repeatable random generation with proper autosuspend/resume behavior.
