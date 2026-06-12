# Research: sources/linux/kernel/sched/autogroup.c

## Purpose
`autogroup.c` implements automatic scheduler task-grouping for processes, mainly to improve interactive scheduling behavior without explicit cgroup management. It creates per-session-like scheduler groups, attaches process thread groups to them, exposes enablement and nice controls, and manages autogroup lifetime through references.

## Important APIs and Data Structures
- `sysctl_sched_autogroup_enabled` toggles autogroup selection.
- `autogroup_default` is the fallback group attached to `root_task_group`.
- `atomic_t autogroup_seq_nr` assigns autogroup IDs.
- Public functions include `autogroup_init()`, `autogroup_free()`, `task_wants_autogroup()`, `sched_autogroup_exit_task()`, `sched_autogroup_create_attach()`, `sched_autogroup_detach()`, `sched_autogroup_fork()`, `sched_autogroup_exit()`, `proc_sched_autogroup_set_nice()`, `proc_sched_autogroup_show_task()`, and `autogroup_path()`.
- Internal helpers manage references and creation: `autogroup_destroy()`, `autogroup_kref_put()`, `autogroup_kref_get()`, `autogroup_task_get()`, `autogroup_create()`, and `autogroup_move_group()`.

## Control Flow
`autogroup_init()` initializes the default autogroup, attaches it to the init task signal struct, and registers the sysctl if enabled. New autogroups are created by allocating `struct autogroup`, creating a scheduler group under `root_task_group`, initializing locks and references, assigning an ID, handling RT-group redirection when configured, and onlineing the group.

`sched_autogroup_create_attach()` creates an autogroup, moves the target process to it, and drops the extra creation reference. `autogroup_move_group()` takes the task's sighand lock, swaps `signal->autogroup`, walks all threads with `for_each_thread()`, calls `sched_move_task()` for each, then drops the previous autogroup reference.

Fork and exit paths acquire or release the signal's autogroup reference. `sched_autogroup_exit_task()` moves an exiting task before it becomes invisible to later group moves. `task_wants_autogroup()` only redirects tasks from `root_task_group` and excludes `PF_EXITING` tasks.

Procfs helpers allow changing an autogroup's nice value after permission, capability, and rate-limit checks. Nice is converted through scheduler priority weights into shares, applied under the autogroup rwsem, and displayed as `/autogroup-ID nice N`.

## Dependencies
The file depends on scheduler task-group APIs, `root_task_group`, `sched_create_group()`, `sched_online_group()`, `sched_move_task()`, `sched_group_set_shares()`, signal locking, krefs, rwsems, security nice checks, capability checks, sysctl, procfs, and optional RT group scheduling.

## Integration Points
It is included from `build_utility.c` when `CONFIG_SCHED_AUTOGROUP` is enabled. It integrates with fork/exit paths through signal autogroup references, with scheduler group selection through `autogroup_task_group()` in the header, with procfs task display and nice controls, and with the boot parameter `noautogroup`.

## Risks
Autogroup membership is per signal struct, so thread-list and sighand locking rules are critical. Races with cgroup attachment and task exit are explicitly handled but remain sensitive to ordering. Reference counts represent possible users, not current attached threads, which can be misread. Changing nice values is a heavy global-lock operation and is rate-limited for unprivileged callers. RT group scheduling uses root RT runqueues, so policy changes interact with the documented bandwidth exception.

## Test and Build Signals
Build coverage requires `CONFIG_SCHED_AUTOGROUP`; sysctl and proc behavior require `CONFIG_SYSCTL` and `CONFIG_PROC_FS`. Runtime signals include `/proc/sys/kernel/sched_autogroup_enabled`, the `noautogroup` boot parameter, per-task proc output showing `/autogroup-ID nice N`, and return codes from `proc_sched_autogroup_set_nice()` such as `-EINVAL`, `-EPERM`, and `-EAGAIN`.
