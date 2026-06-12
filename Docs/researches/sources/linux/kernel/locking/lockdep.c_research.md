# Research: sources/linux/kernel/locking/lockdep.c

## Purpose

`lockdep.c` is the runtime lock dependency validator. It records lock classes, observed acquisition chains, IRQ usage states, wait-context constraints, and lock statistics, then reports lock inversions, circular dependencies, IRQ safe/unsafe inversions, invalid wait contexts, unlock imbalances, held-lock leaks, and freed-held-lock bugs. The file is the implementation behind the public lockdep instrumentation APIs used by mutexes, spinlocks, rwsems, RCU assertions, module unload cleanup, and debug proc output.

## Important APIs and data structures

- `lockdep_init_map_type()` initializes a `struct lockdep_map` with a name, key, subclass cache, wait types, and lock type.
- `lock_acquire()`, `lock_release()`, `lock_downgrade()`, `lock_sync()`, `lock_set_class()`, `lock_is_held_type()`, and pin helpers are the main exported instrumentation entry points.
- `lockdep_register_key()` and `lockdep_unregister_key()` track dynamically allocated `struct lock_class_key` objects so class hashes do not keep stale module or heap pointers.
- `debug_check_no_locks_freed()`, `debug_check_no_locks_held()`, `debug_show_all_locks()`, `debug_show_held_locks()`, `lockdep_sys_exit()`, and `lockdep_rcu_suspicious()` provide diagnostics outside ordinary acquire/release paths.
- Global state includes `lock_classes[]`, `lock_classes_in_use`, class/key/chain hash tables, `list_entries[]` dependency edges, `lock_chains[]`, `chain_hlocks[]`, stack trace storage, and counters exported through `lockdep_internals.h`.
- `struct held_lock` records the current task's lock stack entry. `struct lock_class` represents a class-level identity. `struct lock_list` represents graph edges in `locks_after` and `locks_before`. `struct lock_chain` caches validated acquisition chains by a rolling `chain_key`.
- `struct pending_free` and the `delayed_free` double buffer let class and chain memory be zapped under the graph lock and later returned after RCU readers pass.

## Control flow

Initialization sets sysctls for `prove_locking` and `lock_stat`, initializes per-task lockdep state with `lockdep_init_task()`, and lazily initializes class/free lists via `init_data_structures_once()`. On lock map setup, `lockdep_init_map_type()` validates the key and optionally pre-registers a subclass.

On acquisition, `lock_acquire()` disables IRQs, enters lockdep recursion protection, then calls `__lock_acquire()`. That function resolves or creates a lock class, prepares a `held_lock`, checks nesting and wait-context rules, marks IRQ usage state, computes the rolling chain key, validates a new chain with `validate_chain()`, and finally pushes the entry into the task's held-lock stack. Chain validation checks direct recursive deadlocks, adds `prev -> next` dependency edges with `check_prevs_add()`, searches the dependency graph with BFS for cycles, and checks IRQ-safe to IRQ-unsafe paths.

On release, `lock_release()` reaches `__lock_release()`, finds the matching held lock, validates release balance, records hold-time stats, removes or rewrites held-lock stack entries, and may rebuild chain state for locks held above the released entry. Downgrade and sync paths reuse the same stack model but change read/sync semantics.

Graph search uses a bounded circular queue. BFS walks either `locks_after` or `locks_before`, tracks parent pointers for diagnostic paths, and filters paths to "strong" dependencies so recursive-reader/shared-reader combinations do not create false cycles. New usage bits call `mark_lock()`, which stores stack traces and invokes usage-transition checks.

Cleanup paths remove classes by key ranges or individual maps, zap affected dependency edges and cached chains, and use RCU callbacks before reusing class slots. Selftests can use immediate cleanup while normal module/key cleanup uses delayed RCU freeing.

## Dependencies

This file depends on scheduler task state, IRQ tracing state, RCU, stack trace capture, kallsyms, console emergency sections, hash/bitmap/list helpers, ftrace tracepoints, and the lock events counters. It includes `lockdep_internals.h` for internal constants and proc-visible globals, and `lock_events.h` for lockdep event accounting. It is heavily controlled by `CONFIG_PROVE_LOCKING`, `CONFIG_TRACE_IRQFLAGS`, `CONFIG_LOCK_STAT`, `CONFIG_DEBUG_LOCKDEP`, `CONFIG_LOCKDEP_SMALL`, `CONFIG_SYSCTL`, and NMI IRQ tracing options.

## Integration points

The lock primitive implementations call `lock_acquire()` and `lock_release()` through their debug/instrumentation wrappers. `/proc/lockdep`, `/proc/lockdep_chains`, `/proc/lockdep_stats`, and `/proc/lock_stat` read the globals and helper functions defined here. Module and dynamic-object teardown use `lockdep_free_key_range()`, `lockdep_reset_lock()`, and dynamic key unregistering. RCU and syscall exit diagnostics use the exported suspicious/held-lock checks. Kernel boot calls `lockdep_init()` to print sizing and memory-footprint information.

## Risks

The implementation relies on fixed-size static pools; exhausting classes, edges, chains, stack traces, BFS queue slots, or chain hlock storage disables debugging and prints sizing warnings. Hash collisions are checked only in debug configurations, so chain-key correctness and stable hlock encoding are critical. Lockdep runs in IRQ-sensitive paths and uses recursion counters plus a raw arch spinlock; missing recursion guards can deadlock the validator itself. Dynamic key lifetime is subtle because RCU readers can still walk class hashes while modules or heap objects are being freed. IRQ usage and read-recursive dependency filtering are complex and can produce false positives or miss bugs if lock type/read semantics are encoded incorrectly.

## Test/build signals

Build coverage depends on enabling lock debugging configs such as `CONFIG_LOCKDEP`, `CONFIG_PROVE_LOCKING`, `CONFIG_TRACE_IRQFLAGS`, `CONFIG_LOCK_STAT`, and `CONFIG_DEBUG_LOCKDEP`. Runtime signals include boot-time lockdep sizing messages, lockdep warning splats for intentional selftests, `/proc/lockdep_stats` counters, `/proc/lockdep_chains` chain visibility, and `debug_locks` remaining enabled. Stress coverage can come from lockdep selftests, lock torture workloads, module load/unload cycles that exercise key cleanup, and lock-stat proc reads/writes.
