# Research: sources/linux/drivers/reset/starfive/reset-starfive-jh7100.c

## Purpose
Registers the StarFive JH7100 reset controller using the shared JH71x0 reset implementation.

## Important APIs/Data Structures
Defines reset assert/status register offsets and `jh7100_reset_asserted[4]`, which records the expected status register value when reset lines are asserted for lines with nonstandard polarity.

## Control Flow
Built-in probe maps the MMIO resource and calls `reset_starfive_jh71x0_register()` with assert and status base addresses, asserted-status table, number of reset IDs, and owner module.

## Dependencies
Depends on platform MMIO, the shared JH71x0 helper header, and JH7100 reset binding IDs.

## Integration Points
Compatible string is `starfive,jh7100-reset`. The shared helper supplies the reset ops and polling behavior.

## Risks
Status polarity is encoded in `jh7100_reset_asserted`; missing a special-case bit makes status and polling wrong. The driver suppresses bind attributes, indicating it expects fixed platform binding.

## Test/Build Signals
Build requires `starfive-jh7100.h` reset IDs and the shared helper. Runtime signals are MMIO mapping and successful reset registration for `JH7100_RSTN_END` lines.
