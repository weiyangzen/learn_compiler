# Research: sources/linux/kernel/sched/cpudeadline.c

## Purpose
`cpudeadline.c` maintains the root-domain CPU deadline heap used by SCHED_DEADLINE balancing. It tracks CPUs by the earliest deadline currently queued on each CPU so deadline tasks can find CPUs that either are free of deadline work or have later deadlines.

## Important APIs/Data Structures
- `struct cpudl` contains a raw spinlock, heap size, `free_cpus` mask, and `elements` array.
- `struct cpudl_item` stores a CPU, its deadline, and the CPU's current heap index.
- `cpudl_find()` finds a suitable CPU or mask for a deadline task.
- `cpudl_set()` inserts or updates a CPU's earliest deadline in the max-heap.
- `cpudl_clear()` removes a CPU from the heap and marks it free or offline.
- `cpudl_init()` and `cpudl_cleanup()` allocate and release heap storage.
- Internal heap helpers include `parent()`, `left_child()`, `right_child()`, `cpudl_heapify_up()`, `cpudl_heapify_down()`, and `cpudl_heapify()`.

## Control Flow
The deadline class calls `cpudl_set()` when a CPU has runnable deadline tasks and its earliest deadline changes. The CPU is removed from `free_cpus`, inserted into the max-heap if new, and heapified by deadline order. When the last deadline task leaves a CPU or the CPU goes offline, `cpudl_clear()` removes the heap item, moves the last item into the hole, fixes indices, heapifies, and updates `free_cpus` according to online state.

`cpudl_find()` first prefers CPUs in `free_cpus` intersected with the task affinity mask. On asymmetric-capacity systems it filters out CPUs that do not fit the task, but preserves the highest-capacity fallback if all free CPUs fail the fit test. If no free CPU is usable, it checks the heap maximum: a CPU whose currently earliest deadline is later than the waking task's deadline can accept the task and be returned in `later_mask`.

## Dependencies
The file depends on `sched.h` deadline helpers such as `dl_time_before()` and `dl_task_fits_capacity()`, CPU masks, `arch_scale_cpu_capacity()`, `sched_asym_cpucap_active()`, root-domain lifetime, and callers holding the relevant CPU runqueue lock before set/clear operations.

## Integration Points
- `deadline.c` updates root-domain `rd->cpudl` from enqueue/dequeue, rq online/offline, and migration paths.
- `find_later_rq()` and deadline preemption checks use `cpudl_find()` to select migration targets.
- The heap and `free_cpus` mask are root-domain state, so cpuset and sched-domain partition changes affect its scope through root-domain rebuilds.

## Risks
The heap uses the same `elements` array both as heap storage and CPU-to-index lookup; index maintenance must stay exact during swaps and deletes. `cpudl_find()` is advisory and races with concurrent scheduler changes, so callers must validate final placement under locks. Capacity filtering deliberately falls back to one best-capacity CPU when all free candidates fail fit checks; that favors progress but can place a task on a suboptimal CPU. CPU hotplug requires `free_cpus` to distinguish online free CPUs from offline CPUs.

## Test/Build Signals
Build coverage requires SCHED_DEADLINE and SMP/root-domain support. Runtime signals include correct heap ordering under repeated `cpudl_set()` updates, no stale indices after `cpudl_clear()`, free CPU preference over later-deadline busy CPUs, capacity-aware filtering on asymmetric systems, and stable deadline task migration during CPU hotplug and cpuset partition changes.
