# Research: sources/linux/kernel/workqueue.c

## Purpose
`workqueue.c` implements the Linux kernel generic asynchronous execution subsystem. It maps `work_struct`, `delayed_work`, and `rcu_work` items onto shared worker pools, manages per-CPU, unbound, high-priority, bottom-half, ordered, freezable, power-efficient, and memory-reclaim workqueues, and exposes the exported queue, flush, cancel, allocation, sysfs, CPU hotplug, freezer, watchdog, and diagnostic entry points used by kernel subsystems.

## Important APIs/Data Structures
- `struct worker_pool` owns a backing execution pool: pending `worklist`, idle and busy worker tracking, worker creation timers, attributes, CPU/node association, pool flags, and RCU lifetime.
- `struct pool_workqueue` links one public `workqueue_struct` to one `worker_pool`, tracks `nr_active`, `nr_in_flight` by flush color, inactive throttled work, mayday state, and per-pwq statistics.
- `struct workqueue_struct` is the externally visible workqueue: all `pwqs`, flush state, rescuer, min/max concurrency, unbound attributes, sysfs device, lockdep maps, and per-CPU pwq slots.
- `struct wq_node_nr_active` enforces shared per-NUMA-node active limits for unbound workqueues.
- `struct wq_pod_type` describes CPU grouping for unbound affinity scopes: CPU, SMT, cache, cache shard, NUMA, and system.
- Queueing APIs include `queue_work_on()`, `queue_work_node()`, `queue_delayed_work_on()`, `mod_delayed_work_on()`, and `queue_rcu_work()`.
- Synchronization and lifecycle APIs include `__flush_workqueue()`, `drain_workqueue()`, `flush_work()`, `flush_delayed_work()`, `flush_rcu_work()`, `cancel_work*()`, `cancel_delayed_work*()`, `disable_work*()`, `enable_work()`, `alloc_workqueue_noprof()`, `devm_alloc_workqueue_noprof()`, `apply_workqueue_attrs()`, and `destroy_workqueue()`.
- Scheduler-facing hooks `wq_worker_running()`, `wq_worker_sleeping()`, `wq_worker_tick()`, and `wq_worker_last_func()` maintain concurrency accounting and identity reporting.
- Global system queues such as `system_wq`, `system_unbound_wq`, `system_freezable_wq`, `system_bh_wq`, and high-priority variants are initialized during early boot and exported for subsystem use.

## Control Flow
Work submission starts by setting the work item's pending bit with IRQs disabled. `__queue_work()` chooses the target CPU and `pool_workqueue`, preserves non-reentrancy by checking the previous pool for an already executing instance, increments the correct flush-color in-flight count, then either activates the item onto `pool->worklist` or places it on `pwq->inactive_works` when `max_active` or unbound node limits are exhausted. `kick_pool()` wakes a thread worker or raises the relevant softirq for bottom-half pools.

Thread workers run `worker_thread()`: leave idle state, possibly assume the manager role to create workers, assign pending work to their private scheduled list, and execute each item through `process_one_work()`. `process_one_work()` records busy-hash state, clears pending under the pool lock, runs the callback outside the lock with tracing and lockdep annotations, checks for leaked atomic/lock/RCU state, then decrements in-flight and active counts. Bottom-half workqueues use the analogous `bh_worker()` from softirq context with restart and time bounds.

Concurrency management is driven by `nr_running`, worker flags, and active counts. Sleeping worker scheduler hooks decrement `nr_running` and may wake another worker; waking hooks restore it. CPU-intensive workers and unbound/disassociated workers are excluded from normal concurrency accounting. Unbound workqueues use `wq_node_nr_active` and pending pwq round-robin activation to distribute system-wide `max_active` across NUMA nodes.

Flushes use color rotation. `__flush_workqueue()` advances `work_color`, marks pwqs that have in-flight work in the flush color, waits for `pwq_dec_nr_in_flight()` to complete them, then cascades queued flushers and overflow colors. `flush_work()` inserts a stack barrier behind a queued or currently running target. Cancel and disable paths use `work_grab_pending()` to steal pending work from timers or pool lists while preserving work data state.

Allocation creates the public workqueue, per-CPU or unbound pwqs, optional node-active counters, optional rescuer, lockdep state, and optional sysfs device. Unbound attribute changes prepare new pwqs first, commit them under the pool and workqueue locks, and retire old pwqs by reference count and RCU. Destruction unregisters sysfs, marks the queue destroying, drains it, stops the rescuer, verifies pwqs are idle, removes the workqueue from global lists, and drops pwq references.

CPU hotplug disassociates per-CPU pools instead of migrating every queued item. Offline pools become unbound-like with concurrency management disabled; online pools rebind workers and update unbound pod mappings. Freezer support sets freezable queues' active limits to zero and later restores them. Watchdog support periodically scans pools for lack of progress and dumps workqueue and busy worker state.

## Dependencies
- Public workqueue types, flags, and macros from `<linux/workqueue.h>` and internal worker identity from `workqueue_internal.h`.
- Kernel tasking and scheduler facilities: kthreads, `PF_WQ_WORKER`, task wakeups, scheduler callbacks, nice values, CPU affinity, softirq, irq_work, RCU, completions, timers, and CPU hotplug.
- Locking and debugging infrastructure: raw spinlocks, mutexes, lockdep, debug objects, tracepoints, KASAN auxiliary stack recording, watchdog/NMI touch points, and printk diagnostics.
- CPU topology and masks: NUMA nodes, SMT/cache sharing, housekeeping and isolated CPU masks, `cpu_online_mask`, `cpu_possible_mask`, and affinity scopes.
- Memory management: slab caches, per-CPU allocations, IDR/IDA IDs, RCU freeing, and memory-reclaim rescue semantics.
- Optional configuration blocks: `CONFIG_SYSFS`, `CONFIG_FREEZER`, `CONFIG_SMP`, `CONFIG_WQ_WATCHDOG`, `CONFIG_PREEMPT_RT`, `CONFIG_LOCKDEP`, and CPU-intensive reporting.

## Integration Points
- Kernel subsystems queue asynchronous process-context work through the exported APIs and through the global system workqueues created by `workqueue_init_early()`.
- Scheduler code calls the worker hooks to keep workqueue concurrency management accurate when workers sleep, wake, tick, or need a last executed function identity.
- CPU hotplug paths call `workqueue_prepare_cpu()`, `workqueue_online_cpu()`, `workqueue_offline_cpu()`, and softirq dead-CPU draining helpers.
- Power management uses `freeze_workqueues_begin()`, `freeze_workqueues_busy()`, `thaw_workqueues()`, and `show_freezable_workqueues()`.
- Sysfs exposes workqueue devices under `/sys/bus/workqueue/devices`, per-queue knobs for visible queues, and global unbound cpumask state when `CONFIG_SYSFS` is enabled.
- Boot/module parameters tune unbound CPUs, default affinity scope, power-efficient mode, cache shard sizing, CPU-intensive thresholds, forced round-robin CPU selection, and watchdog/panic behavior.
- Diagnostics integrate with sysrq, task dumps, `/proc` worker comm formatting, `set_worker_desc()`, `print_worker_info()`, and stall watchdog reporting.

## Risks
- Work item state is packed into pointer-aligned `work->data`; incorrect flag, color, or pwq/pool updates can cause lost pending bits, double execution, use-after-free, or stuck flushes.
- Locking order is intricate across `pool->lock`, `wq->mutex`, `wq_pool_mutex`, `wq_pool_attach_mutex`, `wq_mayday_lock`, RCU, and scheduler callbacks; small ordering changes can deadlock or corrupt concurrency counters.
- Active-limit accounting for unbound workqueues spans atomic per-node counters and pwq pending lists; missing a decrement or activation can stall a queue despite available workers.
- `destroy_workqueue()` does not guarantee non-pending delayed works are canceled, so users must cancel timer-side delayed work before destruction.
- Memory reclaim users need `WQ_MEM_RECLAIM`; flushing non-reclaim queues from reclaim contexts risks deadlock and is explicitly warned.
- Ordered workqueue correctness depends on only one effective pwq being unplugged at a time during attribute changes.
- CPU hotplug deliberately avoids migrating queued items; workers may temporarily run with relaxed affinity, so strict-affinity users must flush at the right hotplug phase.
- Bottom-half workqueues run callbacks from softirq context and have different sleeping and cancellation constraints than thread-backed workqueues.
- Watchdog and debug paths are observational and partly lockless; reports may be approximate, though they are designed to avoid disturbing hot paths.

## Test/Build Signals
- Core build coverage depends on normal kernel compilation with `kernel/workqueue.c`; feature-specific branches are compiled by `CONFIG_SMP`, `CONFIG_SYSFS`, `CONFIG_FREEZER`, `CONFIG_WQ_WATCHDOG`, `CONFIG_PREEMPT_RT`, and `CONFIG_LOCKDEP`.
- Early boot validates invariants with `BUG_ON()` while allocating cpumasks, pools, pwq cache, system workqueues, initial workers, unbound attrs, and topology pods.
- Runtime warnings cover invalid queueing during drain/destroy, invalid CPU assumptions, max-active misuse on BH or ordered queues, flush dependency hazards, leaked atomic/lock/RCU state after callbacks, and busy pwqs during destruction.
- Tracepoints record queue, activation, and execution transitions for workqueue tracing.
- Sysfs write paths return `-EINVAL` for malformed cpumasks, invalid nice values, invalid affinity scopes, or bad max-active values, and `-ENOMEM` on allocation failure.
- Stall detection through `workqueue.watchdog_thresh` reports stuck pools and can panic when configured.
