# Research: sources/linux/include/linux/sched/init.h

## Purpose
Declares scheduler initialization entry points for early boot and SMP scheduler setup.

## Important APIs/Data Structures
Exports `sched_init()` and `sched_init_smp()`.

## Control Flow
Boot code calls `sched_init()` to initialize core scheduler state, then later calls `sched_init_smp()` once SMP topology and secondary CPU setup are ready.

## Dependencies
Depends on scheduler implementation and boot ordering; this header itself has no includes beyond guards.

## Integration Points
Used by kernel init code to sequence scheduler setup before regular task scheduling and after SMP discovery.

## Risks
Calling order is significant; SMP scheduler setup assumes earlier core scheduler structures exist. The header cannot enforce boot-stage constraints.

## Test/Build Signals
Build-only declaration coverage plus boot tests on UP and SMP systems, including scheduler domain creation after `sched_init_smp()`.
