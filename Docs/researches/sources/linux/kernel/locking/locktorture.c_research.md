# Research: sources/linux/kernel/locking/locktorture.c

## Purpose

`locktorture.c` is a module-based torture test for kernel locking primitives. It starts writer and optional reader kthreads that repeatedly acquire, hold, and release a selected lock type under randomized delays, optional nesting, CPU affinity, hotplug, scheduler shuffling, RT priority boosting, and periodic statistics.

## Important APIs and data structures

- Module parameters select behavior: `torture_type`, writer/reader counts, CPU binding masks, long holds, nested locks, hotplug cadence, RT boosting, shutdown, stats interval, stutter, and writer FIFO scheduling.
- `struct lock_torture_ops` is the operations vector for each primitive: init/exit, nested lock/unlock, write lock/delay/unlock, task boost, read lock/delay/unlock, IRQ flags, and name.
- `struct lock_torture_cxt` stores selected ops, real reader/writer counts, debug-lock indicator, error count, and per-thread stats arrays.
- Implemented torture types include busted lock, spinlock, spinlock_irq, raw spinlock, raw spinlock_irq, optional BPF raw resource spinlock variants, rwlock, rwlock_irq, mutex, ww_mutex, optional rtmutex, rwsem, and percpu_rwsem.
- `struct lock_stress_stats` records per-thread acquisition and failure counts. `struct call_rcu_chain` supports optional self-propagating RCU callbacks.

## Control flow

`lock_torture_init()` validates the selected `torture_type`, computes reader/writer counts, initializes type-specific locks, allocates stats and task arrays, starts optional RCU callback chains, initializes torture framework features, caps nested lock count, and creates writer, reader, and stats kthreads.

Writer kthreads run `lock_torture_writer()`. Each iteration may sleep, chooses a random nested lockset, optionally skips the main lock when nesting is enabled, applies RT boosting, acquires nested locks, acquires the main write lock, checks for concurrent writer or reader state violations, records acquisition latency if configured, delays while holding the lock, releases state and locks, and honors stutter/stop signals.

Reader kthreads run `lock_torture_reader()`. Each iteration acquires the selected read lock, increments the read-held counter, checks for writer overlap, delays, releases, and stutters. The stats kthread periodically calls `lock_torture_stats_print()`. Cleanup stops kthreads, prints final success/failure/hotplug status, frees stats and cpumasks, stops RCU chains, calls type-specific exit hooks, and ends the torture run.

## Dependencies

The file depends on the kernel torture framework, kthreads, scheduler and RT scheduling APIs, spinlocks, mutexes, ww_mutexes, rtmutexes, rwsems, percpu rwsems, RCU, CPU masks, module parameters, hotplug/shuffle/stutter helpers, slab allocation, and reboot/shutdown support. Optional code is guarded by `CONFIG_BPF_SYSCALL`, `CONFIG_RT_MUTEXES`, and debug-lock config symbols.

## Integration points

It integrates as a loadable or built-in module via `module_init(lock_torture_init)` and `module_exit(lock_torture_cleanup)`. It exercises the lock implementations and their lockdep/debug instrumentation by using ordinary lock APIs plus nesting keys. The optional call_rcu chains deliberately keep RCU grace periods active to increase diagnostic value if a lock stalls.

## Risks

This is intentionally stressful code and can trigger long stalls, lockdep sizing limits, hotplug failures, or shutdown. `lock_is_write_held` and `lock_is_read_held` are test sentinels rather than protected production state, so warnings reflect expected torture detection rather than normal locking style. Parameter combinations can allocate many kthreads or large stats arrays. `lock_busted` is explicitly incorrect and should only be used to verify failure detection. Nested locking is capped at eight because higher values can exhaust lockdep chain hlock storage.

## Test/build signals

Build signals include successful compilation under the selected lock config options and availability of optional torture types only when their configs are enabled. Runtime success is printed in final module parameters as `SUCCESS`, `FAILURE`, or `LOCK_HOTPLUG`, with periodic write/read totals, max/min acquisition counts, and failure flags. Useful signals also include lockdep warnings, acquisition-limit warnings, RCU stall diagnostics when `call_rcu_chains` is enabled, and clean module unload without leaked kthreads or callbacks.
