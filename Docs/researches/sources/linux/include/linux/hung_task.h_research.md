# Research: sources/linux/include/linux/hung_task.h

## Purpose
This header defines optional hung-task blocker tracking. It lets lock acquisition paths record which mutex, semaphore, or rwsem a task is blocked on by encoding the blocker type in the low bits of an aligned lock pointer.

## Important APIs/Data Structures
The blocker type constants are `BLOCKER_TYPE_MUTEX`, `BLOCKER_TYPE_SEM`, `BLOCKER_TYPE_RWSEM_READER`, and `BLOCKER_TYPE_RWSEM_WRITER`; `BLOCKER_TYPE_MASK` reserves the low two bits. `hung_task_set_blocker()` writes the encoded pointer/type to `current->blocker`. `hung_task_clear_blocker()` clears it. `hung_task_get_blocker_type()` extracts the type and `hung_task_blocker_to_lock()` recovers the original lock pointer.

## Control Flow
When `CONFIG_DETECT_HUNG_TASK_BLOCKER` is enabled, a blocking path calls `hung_task_set_blocker(lock, type)` before sleeping. The helper warns if the lock pointer is null or `current->blocker` is already set. If the lock pointer is not sufficiently aligned, it silently skips tracking. On wakeup or abort, the lock path calls `hung_task_clear_blocker()`. The detector can decode `current->blocker` into a lock address and reason. Disabled builds compile these calls into no-ops.

## Dependencies
The header depends on `current`, `task_struct::blocker`, `READ_ONCE()`, `WRITE_ONCE()`, and `WARN_ON_ONCE()`. The feature is guarded by `CONFIG_DETECT_HUNG_TASK_BLOCKER`.

## Integration Points
It integrates with locking primitives and the hung task detector. The detector can use the encoded blocker to produce more actionable diagnostics for tasks stuck in uninterruptible sleep.

## Risks
Pointer alignment is assumed for the low-bit encoding; unaligned locks are ignored. Missing clear calls leave stale blocker state. Nested blocking triggers a warning because only one blocker can be represented. Disabled builds remove all tracking, so diagnostics differ by config.

## Test/Build Signals
Build with blocker detection enabled and disabled. Runtime checks should exercise mutex, semaphore, rwsem reader, and rwsem writer waits, verify stale state is cleared, and confirm unaligned or null lock cases warn or skip as documented.
