# Research: sources/linux/kernel/rcu/rcu.h

## Purpose

`rcu.h` is an internal RCU header shared by RCU implementations, tests, and diagnostics. It defines grace-period sequence helpers, debug object hooks, stall-control helpers, RCU tree traversal/locking wrappers, implementation-specific prototypes, and torture/test integration interfaces.

## Important APIs and Data Structures

- Grace-period sequence helpers: `rcu_seq_ctr()`, `rcu_seq_state()`, `rcu_seq_set_state()`, `rcu_seq_start()`, `rcu_seq_endval()`, `rcu_seq_end()`, `rcu_seq_snap()`, `rcu_seq_current()`, `rcu_seq_started()`, `rcu_seq_done()`, `rcu_seq_done_exact()`, `rcu_seq_completed_gp()`, `rcu_seq_new_gp()`, and `rcu_seq_diff()`.
- Debug helpers: `debug_rcu_head_queue()`, `debug_rcu_head_unqueue()`, `debug_rcu_head_callback()`, and `rcu_barrier_cb_is_done()`.
- Stall helpers and globals include `rcu_stall_is_suppressed()`, `rcu_ftrace_dump()`, and stall timeout/profiling externs.
- Tree helpers include `rcu_init_levelspread()`, node iteration macros, leaf CPU iteration macros, and `raw_spin_*_rcu_node()` wrappers.
- Internal prototypes cover GP control, Tasks RCU, torture, SRCU, lazy callbacks, NOCB binding, and stall notifiers.

## Control Flow

RCU update-side code manipulates grace-period counters by setting low state bits during a GP and advancing to the next counter value on completion. Snapshot helpers compute a future completed value that callers can poll. Tree RCU code uses fanout helpers to derive node spreading, traversal macros to scan nodes, and lock wrappers to preserve ordering across hierarchical lock handoffs.

Conditional sections either provide real extern prototypes or tiny/no-op inline fallbacks depending on `CONFIG_TINY_RCU`, `CONFIG_TREE_RCU`, `CONFIG_TASKS_RCU*`, `CONFIG_RCU_LAZY`, `CONFIG_RCU_STALL_COMMON`, and SRCU flavor.

## Dependencies

The header depends on slab definitions, RCU trace events, RCU node tree definitions for non-tiny builds, debug objects, ftrace dumping, lockdep, spinlocks, CPU masks, task structures, notifier return values, and many RCU Kconfig symbols.

## Integration Points

This header is included by RCU implementation and test files such as `rcuscale.c`. It connects core RCU, SRCU, Tasks RCU, rcutorture, refscale/rcuscale, stall diagnostics, and tracing. It also exposes wrappers that prevent direct misuse of private `rcu_node::lock`.

## Risks

Grace-period sequence arithmetic must tolerate wraparound and state bits; changing it can break polling APIs or callback readiness. Lock wrappers deliberately add `smp_mb__after_unlock_lock()` to restore transitive ordering across tree levels. No-op tiny fallbacks must preserve valid semantics for code compiled across RCU flavors. Stall suppression and ftrace dump helpers can affect diagnostics during failures.

## Test and Build Signals

Build signals include successful compilation across tiny, tree, SRCU, Tasks RCU, RCU lazy, and stall-debug combinations. Runtime signals include correct GP sequence polling, no debug-object warnings for valid callback lifecycle, ordered tree-lock traversal under lockdep/KCSAN, meaningful torture GP data, and stall reports respecting suppression/timeout helpers.
