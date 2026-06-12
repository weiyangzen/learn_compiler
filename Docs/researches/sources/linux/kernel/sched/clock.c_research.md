# Research: sources/linux/kernel/sched/clock.c

## Purpose
`clock.c` implements scheduler clock support. It provides fast nanosecond timestamps for scheduler accounting, handles unstable per-CPU clocks by bounding drift and coupling remote clocks, supports stable/unstable transitions, and exposes idle sleep/wakeup hooks for clocks that can stop in idle.

## Important APIs and Data Structures
- Default weak clock: `sched_clock()`.
- Public clock APIs include `local_clock_noinstr()`, `local_clock()`, `sched_clock_cpu()`, `sched_clock_tick()`, `sched_clock_tick_stable()`, `sched_clock_idle_sleep_event()`, `sched_clock_idle_wakeup_event()`, and weak `running_clock()`.
- Initialization functions include `sched_clock_init()` and late init `sched_clock_init_late()` for unstable-clock builds.
- Static keys include `sched_clock_running` and, when unstable clocks are supported, `__sched_clock_stable`.
- `struct sched_clock_data` stores `tick_raw`, `tick_gtod`, and filtered `clock` per CPU.
- Global offsets `__sched_clock_offset` and `__gtod_offset` align raw sched clock and GTOD time.

## Control Flow
When architectures do not declare unstable sched-clock support, initialization enables the running static key, calls `generic_sched_clock_init()`, and `sched_clock_cpu()` simply returns `sched_clock()` after startup.

With unstable sched clocks, early initialization records a GTOD offset and marks the clock running. Late initialization either marks the clock stable if no instability was reported or disables irqtime clock support. Stability transitions use static keys: `__set_sched_clock_stable()` computes a continuous offset and enables the stable branch, while `clear_sched_clock_stable()` schedules work that snapshots the current filtered clock to all CPUs, disables stable mode, and warns about unstable TSC-like behavior.

`sched_clock_local()` reads the raw clock, computes a nonnegative delta from the last tick, and clamps the resulting clock between a monotonic lower bound and a one-tick upper window. It updates the per-CPU value with a 64-bit cmpxchg loop. `local_clock_noinstr()` chooses stable raw-plus-offset behavior, early raw behavior, or unstable filtered behavior.

`sched_clock_cpu()` returns a timestamp for an arbitrary CPU. For local CPUs it uses `sched_clock_local()`. For remote CPUs it calls `sched_clock_remote()`, which reads local and remote filtered clocks and updates the older side to the newer value to keep runqueue clocks moving monotonically when compared under scheduler locks.

Tick and idle hooks stamp GTOD/raw values, refresh filtered clocks, and resynchronize after idle wakeup unless the clock is stable or timekeeping is suspended.

## Dependencies
The file depends on scheduler clock headers, `sched.h`, jiffies for the weak fallback, static keys, per-CPU storage, timekeeping, tick dependency bits, workqueues, IRQ/preemption controls, cmpxchg64 support, and optional `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`.

## Integration Points
Scheduler code uses `local_clock()` and `sched_clock_cpu()` for runtime accounting and runqueue clock updates. Architecture code may override `sched_clock()` and `running_clock()`. Tick, watchdog, and idle paths call update hooks. The scheduler Makefile includes this source through `build_utility.c`.

## Risks
Comparing clocks across different CPUs can still go backward by design unless scheduler locking/coupling has synchronized them. Stable-to-unstable transitions are inherently lossy and warn that prior clocksources may have reported bad values. Atomic 64-bit reads require special handling on 32-bit builds. `noinstr` and `notrace` constraints limit what can be safely added to these paths.

## Test and Build Signals
Build signals differ for `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`. Runtime logs include messages marking the scheduler clock stable or unstable. Clock correctness is observed through scheduler accounting, tracing timestamps, idle accounting, and absence of warnings about unstable TSC-like clocks. Tests or instrumentation should verify monotonic local CPU timestamps and sane behavior across idle sleep/wakeup and stability transitions.
