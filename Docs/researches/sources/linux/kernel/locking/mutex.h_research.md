# Research: sources/linux/kernel/locking/mutex.h

## Purpose
Defines private non-RT mutex waiter state, owner flag bits, owner access helpers, blocked-on lookup, and debug hook declarations used by `mutex.c`.

## Important APIs/Data Structures
- `struct mutex_waiter` contains the wait-list node, waiting task, optional WW acquire context, and optional debug magic.
- `MUTEX_FLAG_WAITERS`, `MUTEX_FLAG_HANDOFF`, and `MUTEX_FLAG_PICKUP` occupy low bits in `struct mutex::owner`.
- `MUTEX_FLAGS` masks all internal flag bits.
- `__mutex_owner()` extracts the task pointer from `lock->owner`.
- `get_task_blocked_on()` returns the mutex recorded in a task's blocked-on field under `blocked_lock`.
- Debug function declarations are provided when `CONFIG_DEBUG_MUTEXES` is enabled; otherwise they compile to no-ops.

## Control Flow
- Included only for non-RT mutex builds.
- `mutex.c` uses `struct mutex_waiter` when a task enters the slow path.
- Owner helpers support fast-state tests and diagnostics without exposing flag bits to public callers.
- Debug hooks are called at waiter creation, enqueue, dequeue, wake, unlock, and initialization points.

## Dependencies
- Depends on `<linux/mutex.h>`, task blocked-on helpers, raw spinlock guarded task state, and optional debug mutex infrastructure.
- Assumes task pointers are aligned enough for low-bit flag encoding.

## Integration Points
- Private header for `kernel/locking/mutex.c`; external code should use public mutex headers instead.
- The scheduler/debug blocked-on path observes mutex blockers through `get_task_blocked_on()`.
- Debug mutex implementation, if present elsewhere in the build, fills the declared hook functions.

## Risks
- Any change to flag bits must remain consistent with owner encoding in `mutex.c` and task pointer alignment constraints.
- `get_task_blocked_on()` briefly exposes scheduler blocking state and must retain proper locking.
- The header is disabled for `CONFIG_PREEMPT_RT`; moving definitions out of the guard could conflict with RT mutex-backed mutex layout.

## Test/Build Signals
- Compile non-RT mutex configurations with and without `CONFIG_DEBUG_MUTEXES` and `CONFIG_DEBUG_LOCK_ALLOC`.
- Lockdep and DEBUG_MUTEXES reports exercise the debug hook wiring.
- PREEMPT_RT builds should not consume these non-RT-only definitions.
