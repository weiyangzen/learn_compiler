# Research: sources/linux/arch/xtensa/kernel/perf_event.c

## Purpose
- Implements Xtensa's PMU driver for perf, including event encoding, counter allocation, interrupt handling, and stack-callchain collection.

## Important APIs/Data Structures
- `xtensa_pmu_event_init()`, `xtensa_pmu_add()`, `xtensa_pmu_del()`, `xtensa_pmu_start()`, `xtensa_pmu_stop()`, `xtensa_pmu_read()`, `xtensa_pmu_irq_handler()`, and `xtensa_pmu_init()`.
- Kernel and user callchain hooks `perf_callchain_kernel()` and `perf_callchain_user()`.
- Per-CPU event bookkeeping in `struct xtensa_pmu_events` and event-encoding tables `xtensa_hw_ctl[]` and `xtensa_cache_ctl[][][]`.

## Control Flow
- Event init maps generic hardware, cache, or raw perf requests into PMU control-register encodings and rejects unsupported combinations.
- Counter add/start/stop logic allocates a per-CPU counter slot, seeds the period, enables the counter, and updates software counts using `prev_count` / `period_left` bookkeeping.
- The PMI handler scans active counters, acknowledges overflow status, updates counts, reloads sample periods, and emits perf overflow samples using the interrupted `pt_regs`.
- Initialization wires up CPU hotplug setup, the profiling interrupt, and final PMU registration with perf.

## Dependencies
- Depends on generic perf core types, interrupt infrastructure, Xtensa ER register access, and the stacktrace walkers for callchains.

## Integration Points
- Connects generic perf userspace tooling to Xtensa hardware counters and backtrace support.

## Risks
- Counter-allocation and period-reload logic must remain per-CPU correct; mistakes can cause miscounting, lost samples, or spurious interrupts.
- The PMU interrupt path runs in hardirq context and uses raw register accesses, so ordering and status clearing are high risk.

## Test/Build Signals
- Build signal is successful perf-only compilation and CPUHP registration.
- Runtime signals are visible perf events, sane sample counts, and working kernel or user callchains.
