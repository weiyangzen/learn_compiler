# Research: sources/linux/include/linux/percpu_counter.h

## Purpose
Defines approximate counters that combine a global count with per-CPU deltas for write-heavy, read-occasionally workloads.

## Important APIs/Data Structures
On SMP, `struct percpu_counter` contains a raw spinlock, global `s64 count`, optional hotplug list node, and per-CPU `s32` counters. On UP, it is only an `s64 count`. APIs initialize/destroy one or many counters, set, add with batch, compare, limited-add, sync, read approximate count, sum exact count, and increment/decrement/subtract. `PERCPU_COUNTER_LOCAL_BATCH` keeps deltas local until very large overflow thresholds.

## Control Flow
SMP updates usually add to the current CPU counter and fold into `count` when the batch threshold is exceeded. Reads via `percpu_counter_read()` return only the approximate global count, while `percpu_counter_sum()` aggregates all CPU deltas. UP implementations use interrupt disabling around direct count updates.

## Dependencies
Depends on spinlocks, SMP support, CPU hotplug list infrastructure, thread counts, per-CPU allocation, and integer types.

## Integration Points
Used by filesystems and resource trackers that can tolerate bounded read inaccuracy in exchange for cheaper updates.

## Risks
The structure is memory-heavy on large CPU counts. Callers that require exact values must use `sum`, not `read`, especially with local batching. Positive counters may transiently appear slightly negative on SMP, requiring `read_positive()` or `sum_positive()`.

## Test/Build Signals
Tests should cover SMP and UP code paths, multi-counter init/destroy, batch folding, limited-add boundary behavior, CPU hotplug synchronization, and positive-read clamping.
