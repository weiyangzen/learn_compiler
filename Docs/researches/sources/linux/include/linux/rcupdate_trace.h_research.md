# Research: sources/linux/include/linux/rcupdate_trace.h

## Purpose
This header exposes the Tasks Trace RCU read-side API used by tracing, BPF, and code-patching paths that need grace periods covering tasks executing in trace-sensitive regions. It adapts SRCU primitives to a trace-specific RCU domain and provides guard helpers for scoped locking.

## Important APIs/Data Structures
Key APIs are `rcu_read_lock_tasks_trace()`, `rcu_read_unlock_tasks_trace()`, `rcu_read_lock_trace()`, `rcu_read_unlock_trace()`, `call_rcu_tasks_trace()`, `synchronize_rcu_tasks_trace()`, `rcu_barrier_tasks_trace()`, and `rcu_tasks_trace_expedite_current()`. The backing state is the external `rcu_tasks_trace_srcu_struct` when `CONFIG_TASKS_TRACE_RCU` is enabled. Per-task nesting uses `current->trc_reader_nesting` and `current->trc_reader_scp`.

## Control Flow
When Tasks Trace RCU is enabled, lock entry records SRCU reader state, updates lockdep state, and may issue memory barriers unless `CONFIG_TASKS_TRACE_RCU_NO_MB` is selected. Nested `rcu_read_lock_trace()` calls only increment task nesting; the actual SRCU unlock occurs when nesting returns to zero. Callback and synchronization APIs delegate to `call_srcu()`, `synchronize_srcu()`, `srcu_barrier()`, and `srcu_expedite_current()`. When disabled, selected APIs are stubbed with `BUG()` because BPF JIT code may still form their addresses.

## Dependencies
The header depends on scheduler task state, generic RCU/SRCU helpers, lockdep annotations, memory barriers, and cleanup lock guards. It is controlled primarily by `CONFIG_TASKS_TRACE_RCU`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_TASKS_TRACE_RCU_NO_MB`.

## Integration Points
It integrates with trace and BPF users that need task-trace grace periods, with SRCU internals for actual tracking, and with `DEFINE_LOCK_GUARD_0(rcu_tasks_trace, ...)` for scoped cleanup usage.

## Risks
The APIs are specialized and incorrect nesting or unlock pairing can trigger lockdep complaints or break grace-period ordering. The disabled stubs are intentionally fatal, so callers must be build-config aware. Barrier behavior is configuration-sensitive and must match architecture tracing assumptions.

## Test/Build Signals
Build coverage depends on `CONFIG_TASKS_TRACE_RCU`, BPF/tracing configurations, and lockdep builds. Runtime signals include lockdep reader-state warnings, BUG splats from disabled stubs, and Tasks Trace RCU grace-period behavior under tracing or BPF JIT workloads.
