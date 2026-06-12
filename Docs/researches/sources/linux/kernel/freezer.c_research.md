# Research: sources/linux/kernel/freezer.c

## Purpose
`freezer.c` implements task freezing and thawing used by power management, cgroup freezer support, and freezable kernel threads. It decides whether a task should freeze, moves tasks into `TASK_FROZEN`, wakes them to reach the refrigerator, restores saved states on thaw, and exposes `set_freezable()` for kernel threads.

## Important APIs/Data Structures
- `DEFINE_STATIC_KEY_FALSE(freezer_active)` is the global fast-path switch used by freezer checks outside this file.
- `pm_freezing` and `pm_nosig_freezing` describe PM freeze modes and are documented as protected by `system_transition_mutex`.
- `freezer_lock` serializes transitions into and out of frozen state.
- Public APIs are `freezing_slow_path()`, `frozen()`, `__refrigerator()`, `freeze_task()`, `__thaw_task()`, `thaw_process()`, and `set_freezable()`.
- Task fields used include `p->flags`, `p->__state`, and `p->saved_state`; relevant state bits include `TASK_FROZEN`, `TASK_FREEZABLE`, `TASK_NORMAL`, `__TASK_STOPPED`, and `__TASK_TRACED`.

## Control Flow
`freezing_slow_path()` filters out tasks marked `PF_NOFREEZE`, suspend tasks, and OOM victims, then returns true for cgroup freezer, PM no-signal freezing, or PM userspace freezing of non-kthreads. A task that cooperatively freezes calls `try_to_freeze()` and eventually `__refrigerator()`, which repeatedly sets the current task to `TASK_FROZEN`, checks whether freezing remains active, schedules while frozen, and returns to `TASK_RUNNING` once thawed or stopped.

`freeze_task()` is the external request path. Under `freezer_lock`, it checks whether the target is freezing, already frozen, or can be directly converted by `__freeze_task()`. If not, it nudges userspace tasks with a fake signal and kernel threads with `wake_up_state()`. `__thaw_task()` restores a saved freezer state through `task_call_func()` or wakes a task from `TASK_FROZEN`; `thaw_process()` applies that to every thread in a thread group.

## Dependencies
This file depends on scheduler task state handling, signal wakeups, kthread stop checks, cgroup freezer state from `cgroup1_freezing()`, OOM victim state, suspend/global PM state, and task call hooks. It exports freezer symbols for other kernel subsystems.

## Integration Points
- Freezable kernel threads call `set_freezable()` and then use regular `try_to_freeze()` checks.
- Power management code controls `pm_freezing`, `pm_nosig_freezing`, and `freezer_active`.
- Cgroup freezer checks feed into `freezing_slow_path()`.
- Futex wait code marks waits as `TASK_FREEZABLE`, so freezer state can interrupt or coordinate with blocking primitives.

## Risks
- Task state transitions are concurrency-sensitive; `saved_state` must be restored correctly for tasks that were stopped, traced, or sleeping in `TASK_FREEZABLE`.
- Freezing a task with locks held can deadlock; the lockdep warning in `__set_task_frozen()` is a guard but not a recovery mechanism.
- A missed wakeup during thaw would leave tasks stuck in `TASK_FROZEN`; `__refrigerator()` clears stale `saved_state` specifically to allow `__thaw_task()` to wake it.
- OOM victims and suspend tasks are intentionally exempt; changing those rules can affect suspend reliability or OOM recovery.

## Test/Build Signals
- Build signals include successful compilation with PM freezer, cgroup freezer, lockdep, and kthread configurations.
- Runtime signals include suspend/resume tests, freezer cgroup tests, freezable kthread tests, thawing stopped/traced tasks, and verifying OOM victims are not frozen.
