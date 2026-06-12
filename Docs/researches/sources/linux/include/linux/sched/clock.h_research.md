# Research: sources/linux/include/linux/sched/clock.h

## Purpose
Declares scheduler clock interfaces used for per-CPU runtime accounting, scheduler timestamps, idle clock events, and optional IRQ time accounting.

## Important APIs/Data Structures
Key APIs are `sched_clock()`, `sched_clock_noinstr()`, `running_clock()`, `sched_clock_cpu()`, `sched_clock_init()`, `sched_clock_tick()`, `sched_clock_tick_stable()`, `sched_clock_idle_sleep_event()`, `sched_clock_idle_wakeup_event()`, `cpu_clock()`, `local_clock_noinstr()`, `local_clock()`, `enable_sched_clock_irqtime()`, and `disable_sched_clock_irqtime()`.

## Control Flow
Stable-clock builds collapse many helpers to direct `sched_clock()` reads or no-op maintenance. Unstable-clock builds use per-CPU scheduler clock maintenance and expose `__sched_clock_offset` so local clock readings can be related to scheduler clock state. IRQ time accounting is opt-in when configured.

## Dependencies
Includes `linux/smp.h` and depends on architecture/generic clock configuration: `CONFIG_ARCH_WANTS_NO_INSTR`, `CONFIG_GENERIC_SCHED_CLOCK`, `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`, and `CONFIG_IRQ_TIME_ACCOUNTING`.

## Integration Points
Scheduler classes, CPU accounting, tracing, idle, and nohz code use these clocks for timestamps. Architecture code provides or registers the low-level clock source.

## Risks
The header warns that raw `sched_clock()` is not generally monotonic across CPUs. Comparing `cpu_clock()` from different CPUs can go backward on unstable systems. noinstr callers must use the noinstr-safe variant.

## Test/Build Signals
Build across stable/unstable/generic sched-clock configs. Runtime signals include clock monotonicity/per-CPU drift checks, idle sleep/wakeup accounting, and IRQ time accounting enable/disable tests.
