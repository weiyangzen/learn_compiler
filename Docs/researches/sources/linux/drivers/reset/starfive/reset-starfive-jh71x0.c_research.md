# Research: sources/linux/drivers/reset/starfive/reset-starfive-jh71x0.c

## Purpose
Implements the shared StarFive JH71x0 reset-controller operations used by JH7100 and JH7110 drivers.

## Important APIs/Data Structures
`struct jh71x0_reset` stores `reset_controller_dev`, a spinlock, assert/status MMIO bases, and an optional asserted-status bitmap. `reset_starfive_jh71x0_register()` is exported for SoC wrappers.

## Control Flow
Assert/deassert compute register offset and bit from the reset ID, update the assert register under a spinlock, then poll the status register until it matches the expected asserted or deasserted state. `.reset` asserts then deasserts. Status reads the status register and applies optional asserted-bitmap polarity.

## Dependencies
Depends on MMIO accessors, atomic polling, spinlocks, reset-controller core, and the local shared header.

## Integration Points
Called by JH7100 platform probe and JH7110 auxiliary probe. Exports the registration helper with GPL visibility.

## Risks
Status polling times out after 1000 us and can fail if a related clock is gated or hardware status polarity is wrong. The helper assumes assert and status registers are arranged in 32-bit banks.

## Test/Build Signals
Build validates the exported helper and reset ops. Runtime checks should cover assert, deassert, pulse reset, status, and timeout handling on at least one line per bank.
