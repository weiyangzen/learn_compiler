# Research: sources/linux/lib/percpu_counter.c

## Purpose
`percpu_counter.c` implements batched per-CPU counters with a global base count for scalable approximate reads and slower precise sums.

## Important APIs/Data Structures
- `struct percpu_counter` contains a raw spinlock, global `count`, per-CPU s32 counters, and optional hotplug list linkage.
- Public exports include `percpu_counter_set()`, `percpu_counter_add_batch()`, `percpu_counter_sync()`, `__percpu_counter_sum()`, init/destroy-many helpers, compare, and limited-add helpers.
- `percpu_counter_batch` is dynamically computed from online CPU count.

## Control Flow
Adds update the local per-CPU counter until its absolute value reaches the batch threshold, then fold local state into the global count under lock. Architectures with local cmpxchg use an interrupt-safe lockless fast path; others disable interrupts around the decision and update. Precise sum locks the counter and adds online plus dying CPU slots. CPU-dead callbacks fold the departing CPU's counter into every registered global count.

## Dependencies
The file depends on per-CPU allocation, raw spinlocks, CPU hotplug states, debugobjects when enabled, module init, and `linux/percpu_counter.h`.

## Integration Points
Subsystems use these counters when approximate reads are common and exact reads are occasional. CPU hotplug integration keeps counters accurate as CPUs leave, and debugobjects can catch lifetime misuse.

## Risks
Approximate reads can deviate by batch times CPU count. Callers must destroy counters to avoid debugobject warnings and hotplug list leaks. Limited-add assumes sane values far from s64 overflow boundaries. Locking and interrupt behavior differ by architecture capability.

## Test/Build Signals
Build variants should cover `CONFIG_HAVE_CMPXCHG_LOCAL`, CPU hotplug, and debugobjects. Runtime tests should validate batching thresholds, precise sums, CPU-dead folding, compare fast/slow paths, limited-add boundaries, and init/destroy-many memory layout.

