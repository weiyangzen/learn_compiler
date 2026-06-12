# Research: sources/linux/drivers/pwm/pwm-sifive.c

## Purpose
This driver exposes the SiFive PWM IP as a four-channel PWM chip. It compensates for hardware/documentation quirks by treating comparator values as inactive time and presenting normal active-high PWM semantics to consumers.

## Important APIs and Data Structures
`struct pwm_sifive_ddata` stores the parent device, mutex, clock notifier, clock, register base, real period, requested approximate period, and user count. The hardware uses global `PWMCFG` scale for all channels and per-channel `PWMCMP` values.

## Control Flow
Probe maps registers, prepares and enables the clock, detects already enabled comparators, balances the clock enable count for running channels, registers a clock notifier, and registers the chip. Request/free update `user_count`. Apply rejects inverted polarity, computes the 16-bit duty fraction, inverts it into inactive comparator ticks, updates the shared period scale only when allowed, enables the clock if the PWM was off, writes `PWMCMP`, and disables the clock for a disabled target state.

## Dependencies
The driver depends on MMIO, clocks, clock notifiers, mutexes, bitfield helpers, and the PWM core. It does not use OF match data beyond the compatible string `sifive,pwm0`.

## Integration Points
All channels share `PWMCFG_SCALE`, so the driver tracks `approx_period` and rejects conflicting period changes when more than one user exists. Clock rate changes trigger `pwm_sifive_update_clock()` via a notifier to keep `real_period` consistent.

## Risks
The hardware cannot generate 0% duty, so the duty fraction is capped to leave one inactive representation. Period and duty changes can create a transient mixed-setting period. The shared scale means multi-consumer period changes may fail with `-EBUSY`.

## Test and Build Signals
Runtime tests should cover initial enabled clock balancing, clock-rate notifier handling, conflicting multi-user periods, and `.get_state()` duty inversion. Build requires clock notifier support and the PWM core.
