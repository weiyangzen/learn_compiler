# Research: sources/linux/drivers/char/hw_random/stm32-rng.c

## Purpose
Provides a feature-rich hwrng driver for STM32 RNG variants, including newer parts with conditional-reset support, configurable entropy-source settings, health/noise control registers, runtime PM, and system suspend/resume state restoration.

## Important APIs/Data Structures
- `struct stm32_rng_data`: per-compatible hardware capabilities and default configuration (`cr`, `nscr`, `htcr`, `max_clock_rate`, `nb_clock`, `has_cond_reset`).
- `struct stm32_rng_private`: hwrng, MMIO base, bulk clocks, reset control, saved PM config, and policy booleans from DT.
- Error recovery helpers: `stm32_rng_conceal_seed_error_cond_reset()`, `stm32_rng_conceal_seed_error_sw_reset()`, `stm32_rng_conceal_seed_error()`.
- Main data path: `stm32_rng_read()` and initialization path `stm32_rng_init()`.

## Control Flow
- Probe allocates state, maps registers, optionally pulses reset, reads DT booleans (`clock-error-detect`, `st,rng-lock-conf`), selects SoC data, acquires one or two clocks, enables PM autosuspend, and registers hwrng.
- `stm32_rng_init()` enables clocks, clears status, optionally programs full configuration and health registers under `CONDRST`, enables RNG, and polls for `RNG_SR_DRDY`.
- Reads runtime-resume the device, conceal seed errors if present, then loop over 32-bit words. They handle three failure classes: empty FIFO/timeouts, seed errors requiring recovery, and clock errors signaled via `CEIS`.
- PM callbacks disable RNGEN on runtime suspend and save/restore register programming across system sleep.

## Dependencies
- Platform bus, OF match data, bulk clock API, reset controls, runtime PM, `readl_relaxed_poll_timeout_atomic()`, hwrng core.

## Integration Points
- OF compatibles `st,stm32-rng`, `st,stm32mp13-rng`, `st,stm32mp25-rng`.
- Quality is set to `900` and configuration is partly driven by DT booleans.

## Risks
- Recovery loops tolerate only `RNG_NB_RECOVER_TRIES`; persistent seed errors become `-ENOTRECOVERABLE`.
- Clock-order normalization for two-clock systems assumes IDs `"core"` and the other entry are present.
- The driver rewrites configuration registers during resume and depends on subtle hardware requirements around `CONDRST`.

## Test/Build Signals
- Build depends on PM, reset, bulk-clock, and OF support.
- Runtime failures log timeouts, unrecoverable seed errors, or bad clock conditions; successful operation is mostly silent after probe.
