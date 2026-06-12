# Research: sources/linux/kernel/trace/trace_clock.c

## Purpose
`trace_clock.c` implements timestamp sources used by tracers. It offers fast local clocks, a less-local but scalable clock, jiffies-based timestamps, a globally monotonic serialized clock, and an atomic counter clock.

## Important APIs/Data Structures
- `trace_clock_local()` returns `sched_clock()` with preemption disabled.
- `trace_clock()` returns `local_clock()`.
- `trace_clock_jiffies()` returns a jiffies-derived clock value.
- `trace_clock_global()` maintains global monotonic ordering with `trace_clock_struct.prev_time` and an arch spinlock.
- `trace_clock_counter()` increments `trace_counter`.

## Control Flow
Local and medium clocks return architecture/scheduler clock values directly with minimal protection. The global clock disables local IRQs, reads the previous global timestamp with a barrier, computes this CPU's sched clock, clamps it so it never moves backward relative to `prev_time`, and tries to update `prev_time` under a spin trylock. In NMI context or if locking fails, it returns the clamped value without risking a lockup. The counter clock simply returns an atomic increment.

## Dependencies
The file depends on scheduler clock APIs, irq flag helpers, arch spinlocks, atomic64, jiffies conversion, per-CPU CPU IDs, and module exports.

## Integration Points
- Exported clocks are selected through trace clock configuration and called by trace event timestamping paths.
- `trace_benchmark.c` uses `trace_clock_local()` to measure tracepoint overhead.
- Tracers choose clocks based on their precision, ordering, and overhead needs.

## Risks
- `trace_clock_local()` is fast but not coherent across CPUs or idle transitions.
- `trace_clock_global()` improves cross-CPU monotonicity but can still return without updating shared state in NMI or lock contention cases.
- Jiffies reads are intentionally approximate and can look bogus on small 32-bit race windows.
- The global clock's serialization cost can be significant on hot paths.

## Test/Build Signals
- Build validates exported GPL symbols and architecture spinlock initialization.
- Runtime tests should switch trace clocks and verify trace timestamps are nondecreasing where promised, especially for the global and counter clocks.
- Stress tests should cover NMI, IRQ-disabled, and high-concurrency tracing paths.
