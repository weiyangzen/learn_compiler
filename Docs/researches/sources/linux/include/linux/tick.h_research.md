# Research: sources/linux/include/linux/tick.h

## Purpose
Declares tick, clockevent, broadcast, NO_HZ, and full-dynticks dependency APIs used by scheduler, idle, RCU, and timekeeping code.

## Important APIs/Data Structures
Enums define broadcast modes/states and tick dependency bits. APIs include tick init/suspend/resume, CPU dying and timekeeping handover hooks, freeze/unfreeze, irq-enter handling, broadcast control, NO_HZ idle helpers, CPU idle/iowait time queries, full-dynticks dependency setters/clearers, task-switch hooks, and user-enter preparation.

## Control Flow
Clockevent setup initializes ticks. Idle and interrupt paths stop, retain, restart, or account ticks. Broadcast helpers handle CPUs whose local timers cannot fire. Full-dynticks code records dependencies that force ticks back on for POSIX timers, perf, scheduler, unstable clocks, or RCU.

## Dependencies
The header depends on clockchips, irq flags, percpu data, context tracking, cpumasks, scheduler, RCU, and static keys. Many APIs are compiled to stubs depending on `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, suspend, hotplug, and broadcast settings.

## Integration Points
Scheduler idle, CPU hotplug, RCU no-CB handling, clockevent devices, suspend/resume, and full-dynticks isolation use this header.

## Risks
Stub return types vary between bool/int-like helpers but preserve call compatibility. Full-dynticks helpers intentionally short-circuit through static-key checks. CPU expressions in `tick_nohz_full_cpu()` are evaluated after the enabled check.

## Test/Build Signals
Build with generic clockevents, broadcast, NO_HZ common/full, CPU hotplug, and suspend permutations. Runtime tests should validate idle tick stopping, broadcast enter/exit, dependency masks, CPU isolation, and hotplug teardown.
