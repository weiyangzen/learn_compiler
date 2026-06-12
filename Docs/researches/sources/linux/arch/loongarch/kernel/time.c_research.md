# Research: sources/linux/arch/loongarch/kernel/time.c

## Purpose
Initializes LoongArch timer, clockevent, clocksource, sched_clock, and paravirtual time support around the constant counter facility.

## Important APIs/data structures
- Global frequencies `cpu_clock_freq` and `const_clock_freq`.
- Per-CPU `constant_clockevent_device`.
- `constant_clockevent_init()`, `constant_clocksource_init()`, and `time_init()` are the key setup hooks.
- `save_counter()` and `sync_counter()` coordinate counter offset alignment across CPUs.

## Control flow
- `time_init()` derives `const_clock_freq` from CPUCFG or falls back to CPU clock, computes an initial counter offset, registers the clockevent and clocksource, and finally invokes `pv_time_init()`.
- Clockevent setup configures a per-CPU timer IRQ, registers oneshot/periodic/shutdown methods, requests the per-CPU timer interrupt once, and installs CPU hotplug hooks that enable timer interrupts on startup and clear them on teardown.
- Timer interrupts clear the CSR timer interrupt and call the current event handler.
- The clocksource and sched_clock both read `get_cycles64()`.

## Dependencies
- Generic clockevent/clocksource/cpuhotplug core, LoongArch timer CSRs, per-CPU IRQ mapping, and paravirtual time hooks.
- `setup.c` provides `cpu_clock_freq`; `smp.c` calls `sync_counter()` during secondary CPU bring-up.

## Integration points
- Provides both the scheduler-visible time base and the periodic/oneshot interrupt source for the architecture.
- Paravirtual steal time setup is intentionally chained here after native counter setup.

## Risks
- Counter synchronization across CPUs depends on `CNTC` offset programming and coordinated startup timing.
- Timer IRQ mapping/request happens lazily and once; failures degrade the entire timer subsystem.

## Test/build signals
- Boot logs announce constant clockevent and clocksource registration.
- Correct timer interrupts, stable sched_clock behavior, and synchronized secondary CPU counters are the runtime signals.
