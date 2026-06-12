# Research: sources/linux/include/linux/sched/autogroup.h

## Purpose
Declares scheduler autogroup interfaces that create, attach, detach, fork, and tear down automatic task groups for interactive scheduling behavior.

## Important APIs/Data Structures
Exports `sched_autogroup_create_attach()`, `sched_autogroup_detach()`, `sched_autogroup_fork()`, `sched_autogroup_exit()`, `sched_autogroup_exit_task()`, proc helpers `proc_sched_autogroup_show_task()` and `proc_sched_autogroup_set_nice()` under procfs, plus `root_task_group` when cgroup scheduling is enabled.

## Control Flow
When `CONFIG_SCHED_AUTOGROUP` is enabled, task and signal lifetime events call into the autogroup implementation. Otherwise all lifecycle hooks compile to empty inline functions, preserving call sites without runtime cost.

## Dependencies
Forward-declares `signal_struct`, `task_struct`, `task_group`, and `seq_file`; depends on `CONFIG_SCHED_AUTOGROUP`, `CONFIG_PROC_FS`, and `CONFIG_CGROUP_SCHED`.

## Integration Points
Ties scheduler grouping to fork/exit/session behavior and procfs control. It also bridges autogroup scheduling with cgroup task-group infrastructure through `root_task_group`.

## Risks
Proc nice changes and task-group attachment must match scheduler locking rules in implementation files. Disabled configs silently no-op, so code must not rely on side effects when autogroup is unavailable.

## Test/Build Signals
Build with autogroup/procfs/cgroup combinations. Runtime signals include proc autogroup display/set-nice tests and fork/exit group lifetime stress.
