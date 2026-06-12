# Research: sources/linux/include/linux/freezer.h

## Purpose
This header declares the process/kernel-thread freezer API used by power management and cgroup v1 freezer paths. It provides state queries, freeze/thaw entry points, and task helpers, with disabled stubs when freezer support is not configured.

## Important APIs/Data Structures
- With `CONFIG_FREEZER`, `freezer_active` is a static key, and `pm_freezing`, `pm_nosig_freezing`, and `freeze_timeout_msecs` expose PM freezer state.
- `frozen()`, `freezing()`, and `freezing_slow_path()` query task state.
- `__thaw_task()`, `__refrigerator()`, `freeze_processes()`, `freeze_kernel_threads()`, `thaw_processes()`, `thaw_kernel_threads()`, and `thaw_process()` implement freezer transitions.
- `try_to_freeze()` checks current task state, validates lock state for freezable tasks, and enters the refrigerator.
- `freeze_task()` and `set_freezable()` support individual task setup.
- `cgroup1_freezing()` is available only with `CONFIG_CGROUP_FREEZER`.

## Control Flow
PM or cgroup v1 code activates freezing, tasks periodically call `try_to_freeze()`, and freezable tasks enter `__refrigerator()` until thawed. Kernel threads can opt in with `set_freezable()`. Thaw functions release frozen tasks after suspend/hibernate or cgroup transitions.

## Dependencies
The header depends on debug locks, scheduler/task state, wait queues, atomics, and jump labels.

## Integration Points
It integrates system suspend/hibernate with task scheduling and cgroup v1 freezer behavior. The comments explicitly note that cgroup v2 freezer uses job control instead.

## Risks
Tasks that fail to call `try_to_freeze()` may block suspend. Freezing while holding locks can deadlock; `try_to_freeze()` checks for held locks unless `PF_NOFREEZE` is set. Disabled builds return `-ENOSYS` for freeze entry points and false/no-op for queries.

## Test/Build Signals
Build with and without `CONFIG_FREEZER` and `CONFIG_CGROUP_FREEZER`. Runtime signals include freeze timeout behavior, frozen task accounting, no-lock warnings, successful thaw, and suspend/resume stability.
