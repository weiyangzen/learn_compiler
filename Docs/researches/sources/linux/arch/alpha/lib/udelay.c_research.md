# Research: sources/linux/arch/alpha/lib/udelay.c

## Purpose
Implements Alpha busy-wait delay primitives using the cycle counter and calibrated loop scaling.

## Important APIs/Data Structures
- Macros/constants such as `LPJ`: they shape the implementation details or calling contract.
- Exported symbols `__delay`, `udelay`, and `ndelay`: visible integration points for the rest of the kernel.

## Control Flow
`__delay()` spins on `rpcc` deltas until the requested loop count expires. `udelay()` and `ndelay()` convert time units into scaled loop counts using `HZ` and either the global or per-CPU `loops_per_jiffy` source, then pass the high 32-bit result into `__delay()`.

## Dependencies
- Header dependencies: `linux/module.h`, `linux/sched.h`, `asm/param.h`, `asm/smp.h`, and `linux/delay.h`.
- Configuration coupling: `CONFIG_SMP`.

## Integration Points
This file backs the Alpha delay API used by low-level timing-sensitive code and adapts the implementation for SMP by reading per-CPU calibration state when configured.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- The file tends to trade readability for low-level efficiency, so future modifications need careful review against the original architectural assumptions.

## Test/Build Signals
- Export visibility: `__delay`, `udelay`, and `ndelay`.
- Compile-time variability is visible through `CONFIG_SMP`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
