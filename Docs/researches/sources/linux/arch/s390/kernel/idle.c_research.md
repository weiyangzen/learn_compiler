# Research: sources/linux/arch/s390/kernel/idle.c

## Purpose
Implements s390 CPU idle entry/accounting, including enabled-wait PSW idle transitions and per-CPU exposure of idle counters through sysfs.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(struct s390_idle_data, s390_idle)`: per-CPU idle timing storage.
- `account_idle_time_irq()`: charges time spent in enabled wait when an interrupt wakes the CPU.
- `arch_cpu_idle()`: architecture idle loop body.
- `arch_cpu_idle_enter()`, `arch_cpu_idle_exit()`, `arch_cpu_idle_dead()`: hooks required by the generic idle framework.
- Sysfs attributes `idle_count` and `idle_time_us` expose the per-CPU counters.

## Control Flow
- `arch_cpu_idle()` sets the enabled-wait PSW mask, records entry timestamps and optional multithreading diagnostics, sets CPU flags, enables branch prediction with `bpon()`, and loads the wait PSW.
- Wakeup occurs through interrupt entry code, which notices `CIF_ENABLED_WAIT` and calls `account_idle_time_irq()` to update per-CPU counters and generic idle time accounting.
- `arch_cpu_idle_dead()` delegates to `cpu_die()` for offlined CPUs.

## Dependencies
- Depends on lowcore timestamps, CPU timer helpers, idle flags, NMI/SMP headers, and trace/events power infrastructure.
- The real exit accounting path is coupled with `irq.c` and `entry.S`, which clear idle flags and adjust timers on wakeup.

## Integration Points
- Generic idle code invokes `arch_cpu_idle()`.
- Interrupt handling uses the `CIF_ENABLED_WAIT` flag and timestamps stored here to charge idle time.
- CPU devices expose the per-CPU sysfs attributes through the generic device model.

## Risks
- Accurate idle accounting depends on entry/interrupt code maintaining the idle flags and timestamps correctly.
- The PSW mask must include the right wakeup classes; otherwise CPUs could miss intended wake events.
- The file itself is simple, but it relies on tight coordination with low-level interrupt entry.

## Test/Build Signals
- Runtime signals include correct idle statistics in sysfs and scheduler/accounting data.
- CPU offlining validates `arch_cpu_idle_dead()`.
- There are no local tests; breakage would appear as wrong idle time, CPUs not entering wait, or wakeup accounting bugs.
