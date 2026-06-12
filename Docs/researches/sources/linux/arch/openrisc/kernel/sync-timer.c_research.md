# Research: sources/linux/arch/openrisc/kernel/sync-timer.c

## Purpose
Synchronizes per-CPU OpenRISC timer counters across SMP systems by coordinating master/slave polling loops.

## Important APIs/Data Structures
- functions: `synchronise_count_master`, `synchronise_count_slave`
- macros/constants: `COUNTON`, `NR_LOOPS`

## Control Flow
One CPU acts as the timing master while others spin in bounded loops, repeatedly sampling counters until all CPUs agree on a synchronized starting point.

## Dependencies
- Direct includes: `linux/kernel.h`, `linux/irqflags.h`, `linux/cpumask.h`, `asm/time.h`, `asm/timex.h`, `linux/atomic.h`, `asm/barrier.h`, `asm/spr.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `synchronise_count_master`, `synchronise_count_slave`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
