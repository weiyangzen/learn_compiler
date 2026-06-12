# Research: sources/linux/kernel/sched/cpupri.c

## Purpose
`cpupri.c` implements root-domain CPU priority tracking for real-time scheduling and deadline integration. It keeps CPU masks grouped by the highest runnable RT priority on each CPU so migration code can find a CPU running lower-priority work in near constant time.

## Important APIs/Data Structures
- `convert_prio()` maps scheduler priorities to `CPUPRI_INVALID`, `CPUPRI_NORMAL`, RT priority buckets 1-99, or `CPUPRI_HIGHER`.
- `struct cpupri` contains `pri_to_cpu[]` vectors and a `cpu_to_pri` reverse map.
- `struct cpupri_vec` contains an atomic count and a CPU mask for one priority bucket.
- `cpupri_find()` searches for CPUs with lower priority than a task.
- `cpupri_find_fitness()` adds an optional CPU fitness predicate, used by capacity-aware placement.
- `cpupri_set()` moves a CPU between priority buckets.
- `cpupri_init()` and `cpupri_cleanup()` allocate masks and reverse-map storage.

## Control Flow
When a runqueue's highest priority changes, scheduler code calls `cpupri_set()` with the CPU and new priority. The function converts scheduler priority to a cpupri bucket, adds the CPU to the new bucket mask and count first, then removes it from the old bucket, using memory barriers so lockless readers see either the old or new state. `cpupri_find_fitness()` converts the task priority and scans buckets lower than that priority. For each nonempty bucket, it intersects the bucket mask with task affinity and active CPUs, optionally filters with a fitness callback, and returns a candidate mask. If all fit-aware candidates are rejected, it retries without the fitness predicate to prefer priority correctness over capacity fit.

## Dependencies
The file depends on scheduler internals, RT priority constants, cpumask operations, atomic counters, memory barriers, active CPU masks, and callers holding the relevant runqueue lock for `cpupri_set()`.

## Integration Points
- Root domains own `struct cpupri` and initialize it during scheduler domain setup.
- RT balancing uses it to find CPUs with lower-priority RT load.
- Deadline code updates cpupri to `CPUPRI_HIGHER` when deadline work is present and restores RT priority state when deadline work drains.
- Capacity-aware scheduling can pass a fitness function through `cpupri_find_fitness()`.

## Risks
Readers are intentionally racy and rely on count/mask ordering barriers; changing update order can make eligible CPUs disappear transiently from migration searches. The add-before-remove sequence is important when raising runqueue priority. Fitness fallback can place work on a CPU that does not fit capacity if that is necessary to preserve RT priority semantics. Initialization must allocate a cpumask for every priority bucket; partial allocation failures must free already allocated masks.

## Test/Build Signals
Build coverage requires RT scheduling and SMP root-domain support. Runtime checks should exercise priority transitions among invalid, normal, RT buckets, and higher-than-RT, verify candidate masks respect task affinity and `cpu_active_mask`, confirm fit-aware fallback behavior on asymmetric capacity systems, and stress concurrent find/set paths through RT wakeup, push, pull, and CPU hotplug workloads.
