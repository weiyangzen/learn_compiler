# Research: sources/linux/include/linux/workqueue.h

## Purpose
This header defines the core public workqueue API for deferred process-context and bottom-half work. It covers work item bit layout, delayed and RCU work wrappers, workqueue attributes, initializers, queueing, flushing, cancellation, disabling, system workqueues, unbound affinity, freezer/sysfs/watchdog hooks, and initialization.

## Important APIs/data structures
- Work data bit definitions encode pending/inactive/pool-workqueue/link/static flags, flush colors, off-queue flags, disable depth, and last pool ID in `work_struct.data`.
- `struct delayed_work` wraps `work_struct` with a timer and target workqueue/CPU.
- `struct rcu_work` wraps `work_struct` with an RCU head and target workqueue.
- `enum wq_affn_scope`, `struct workqueue_attrs`, `enum wq_flags`, and `enum wq_consts` describe unbound worker affinity, strictness, ordering, priority, reclaim, freezability, BH execution, concurrency limits, and power-efficient behavior.
- Initializers include `DECLARE_WORK`, `INIT_WORK`, delayed/deferrable/RCU variants, and on-stack/debug-object variants.
- Queue APIs include `queue_work*()`, `queue_delayed_work*()`, `mod_delayed_work*()`, `queue_rcu_work()`, and system `schedule_work*()` helpers.
- Lifecycle/control APIs include allocation, devm allocation, ordered workqueue creation, destroy, flush/drain, cancel, disable/enable, max/min active updates, busy checks, diagnostics, sysfs registration, freezer hooks, CPU hotplug hooks, and workqueue init.

## Control flow
Callers initialize a work item with a callback, queue it on a target workqueue, and worker threads or BH context execute the callback when scheduling and concurrency rules allow. Delayed work first arms a timer that later queues the embedded work. RCU work queues after an RCU grace period. Flush and drain paths wait for queued/executing work, while cancel and disable paths prevent or synchronize future execution.

## Dependencies
The header depends on allocation tagging, timers, linkage, bitops, lockdep, thread/CPU mask types, atomics, RCU, and `workqueue_types.h`. It references task, device, cpumask, lock class, freezer, sysfs, and CPU hotplug infrastructure.

## Integration points
Workqueues are used across drivers, filesystems, networking, memory reclaim, PM freezer, CPU hotplug, softirq BH work, and diagnostics. The predefined `system_*_wq` instances provide common execution domains, while custom workqueues give subsystems isolation and reclaim guarantees.

## Risks
Flushing system-wide workqueues is warned against because it can cause broad stalls or deadlocks. `WQ_MEM_RECLAIM` is required for workqueues used in reclaim paths. Queueing has memory-ordering guarantees only when it returns true. On-stack work requires matching destroy calls with debug objects. Delayed work timers and cancellation require careful lifetime handling.

## Test/build signals
Build with SMP/UP, lockdep, debug objects, freezer, sysfs, WQ watchdog, and BH workqueue configurations. Runtime signals include queue/cancel/flush ordering, delayed timing, RCU work after grace periods, CPU hotplug survival, reclaim progress, ordered execution, and lockdep-clean on-stack work.
