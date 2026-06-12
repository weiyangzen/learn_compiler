# Research: sources/linux/block/ioprio.c

## Purpose
This file implements the `ioprio_set(2)` and `ioprio_get(2)` system calls plus capability validation for I/O priority classes. It is the task-level control plane that lets userspace assign or query block I/O priority by process, process group, or user.

## Important APIs/Data Structures
- `ioprio_check_cap()` validates the encoded class and level combination and enforces elevated privilege for realtime I/O priority.
- `SYSCALL_DEFINE3(ioprio_set, ...)` applies a new priority to one task, all tasks in a process group, or all tasks owned by a user.
- `SYSCALL_DEFINE2(ioprio_get, ...)` returns either the raw per-task value or the best effective value across a group or user.
- `get_task_ioprio()` and `get_task_raw_ioprio()` wrap security hooks and task locking around `io_context` inspection.
- `ioprio_best()` chooses the numerically better priority when aggregating results.

## Control Flow
- `ioprio_set()` first validates the requested class/level, then selects the target set by `which` and walks tasks under RCU and, for groups, `tasklist_lock`.
- Each target task is updated through `set_task_ioprio()`, and the first error aborts the batch.
- `ioprio_get()` mirrors the selector logic, but aggregates results: process returns the raw stored value, while process-group and user queries compute the best accessible priority among matching tasks.
- Security hooks (`security_task_getioprio`) gate read access before reading task state.

## Dependencies
- Uses task, credential, capability, pid-namespace, and LSM interfaces from the scheduler and security subsystems.
- Depends on block-layer helpers declared via `<linux/blkdev.h>` for task I/O priority setters/getters.

## Integration Points
- Supplies task priority state consumed later by the block layer and schedulers such as `mq-deadline`, which maps request I/O priority classes into scheduler-specific buckets.
- Exposes the syscall ABI documented in block I/O priority documentation and used by tools like `ionice`.

## Risks
- Group and user scans iterate live task lists; lock ordering and lifetime rules must remain correct or task walks can race with exit.
- Realtime I/O priority is privileged, so capability checks are security-sensitive.
- `ioprio_get()` preserves historical behavior for per-process raw values, which can differ from effective priority derived elsewhere.

## Test/Build Signals
- Build success is mainly about syscall table integration and task helper availability.
- Useful tests include `ionice`-style set/get round trips for all selector modes, privilege failures for RT class, and aggregation behavior across mixed-priority process groups.
