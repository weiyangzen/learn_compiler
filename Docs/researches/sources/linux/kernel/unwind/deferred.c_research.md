# Research: sources/linux/kernel/unwind/deferred.c

## Purpose

`deferred.c` implements deferred user-space stack unwinding. It lets callers request a user stack trace from contexts that cannot fault immediately, then performs the unwind later in task work when returning toward user mode.

## Important APIs/Data Structures

- `unwind_user_faultable()` performs or reuses a faultable user unwind for the current task.
- `unwind_deferred_request()` queues callback work and returns a context cookie.
- `unwind_deferred_init()` registers an `unwind_work` callback and assigns a bit.
- `unwind_deferred_cancel()` unregisters callbacks and clears pending bits from all tasks.
- `unwind_task_init()`, `unwind_task_free()`, and `unwind_deferred_task_exit()` manage per-task state.
- `unwind_srcu`, `callbacks`, and `unwind_mask` protect callback registration and dispatch.

## Control Flow

Each task has `unwind_task_info` with a pending mask, task-work item, cache, and cookie. A request validates that the current task is a user task still in user-mode entry context, assigns a per-CPU cookie under interrupts disabled, atomically sets the caller bit plus `UNWIND_PENDING`, and queues task work. When task work runs, `process_unwind_deferred()` clears pending, calls `unwind_user_faultable()`, and invokes registered callbacks whose bits were set, marking cache-completed bits to avoid repeated unwinds for the same entry context.

Cancellation removes the callback under a mutex, marks its bit invalid, waits for SRCU readers, and clears that bit from every thread and unwind cache.

## Dependencies

The file depends on task work, scheduler task state, user unwind APIs, SRCU, RCU task iteration, IRQ guards, NMI-safe cmpxchg availability, per-CPU counters, and slab allocation.

## Integration Points

Callers that need user stacks from tracing or profiling contexts register `unwind_work` callbacks and request deferred unwinds. `unwind_user()` from `user.c` is the actual stack-walking backend used in faultable context.

## Risks

NMI requests are only valid on architectures with NMI-safe cmpxchg. Bit allocation is finite and shares reserved bits for pending/used state. Cancellation must clear all task masks after SRCU synchronization. Cache reuse assumes the user stack is stable during a kernel entry context.

## Test/Build Signals

Build with and without `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`. Runtime checks include repeated requests returning the same cookie, callback cancellation while tasks have pending bits, task exit processing, and faultable unwind cache reuse for multiple callbacks in one entry context.
