# Research: sources/linux/kernel/sched/autogroup.h

## Purpose
`autogroup.h` declares the scheduler autogroup interface and provides no-op fallbacks when autogroup scheduling is disabled. It is the boundary between generic scheduler code and the optional autogroup implementation.

## Important APIs and Data Structures
- `struct autogroup` contains a `kref`, backing `task_group`, rwsem lock, ID, and nice value when `CONFIG_SCHED_AUTOGROUP` is enabled.
- Declarations include `autogroup_init()`, `autogroup_free()`, `task_wants_autogroup()`, and `autogroup_path()`.
- `task_group_is_autogroup()` checks whether a task group has autogroup metadata.
- `autogroup_task_group()` conditionally returns `p->signal->autogroup->tg` instead of the supplied task group.
- Disabled-config stubs return default behavior and avoid autogroup dependency.

## Control Flow
With autogroup enabled, callers pass a task and current task group to `autogroup_task_group()`. The helper reads `sysctl_sched_autogroup_enabled`; if enabled and `task_wants_autogroup()` accepts the task/group pair, it returns the task's signal autogroup task group. Otherwise it returns the original group.

With autogroup disabled, initialization and free functions become empty, `task_group_is_autogroup()` returns false, `autogroup_task_group()` always returns its input, and `autogroup_path()` writes no path.

## Dependencies
The header includes `sched.h` for `task_struct` and `task_group` context. Enabled builds depend on `struct task_group` carrying an `autogroup` pointer and on `signal_struct` carrying an autogroup pointer.

## Integration Points
Scheduler code can include this header and call autogroup helpers without scattering `CONFIG_SCHED_AUTOGROUP` checks. `build_utility.c` includes `autogroup.c` when configured, while this header exposes the common inline selection path used by scheduler grouping logic.

## Risks
`autogroup_task_group()` assumes the caller is in a context where `p->signal->autogroup` is valid if autogroup is enabled and wanted. The no-op fallback must stay behaviorally neutral so disabled builds do not accidentally alter task-group placement. `task_group_is_autogroup()` relies on `tg->autogroup` being maintained correctly by the implementation.

## Test and Build Signals
Compile-time signals are primarily enabled versus disabled `CONFIG_SCHED_AUTOGROUP` builds. Runtime confirmation in enabled builds comes from autogroup task placement and path display; disabled builds should show no autogroup paths and should route tasks through their original task groups.
