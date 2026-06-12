# Research: sources/linux/kernel/power/process.c

## Purpose
`process.c` implements task and workqueue freezing and thawing for suspend and hibernation transitions. It separates userspace freezing from freezable kernel-thread freezing and coordinates with usermode-helper and OOM-killer controls.

## Important APIs/Data Structures
- `freeze_timeout_msecs` is the tunable timeout for freezing tasks.
- `try_to_freeze_tasks(bool user_only)` loops over tasks, invokes `freeze_task()`, optionally freezes workqueues, backs off sleeps, and reports blockers.
- `freeze_processes()` freezes userspace, disables usermode helpers, sets `PF_SUSPEND_TASK`, clears wakeup state, and disables the OOM killer.
- `freeze_kernel_threads()` freezes remaining freezable tasks and workqueues without userspace signaling.
- `thaw_processes()` reverses full userspace/kernel freezing, enables OOM and usermode helpers, clears freezer state, and thaws all tasks.
- `thaw_kernel_threads()` only thaws kernel threads and workqueues.

## Control Flow
Suspend and hibernation first call `freeze_processes()`. It disables usermode-helper execution, marks the caller immune to freezing, enables the freezer static key, clears wakeup accounting, and waits for user tasks to enter the refrigerator. If successful, it fully disables usermode helpers and then disables the OOM killer with the same timeout budget. Any failure thaws processes.

Hibernation and freezer-enabled suspend then call `freeze_kernel_threads()`, which sets `pm_nosig_freezing`, freezes workqueues, and waits for remaining freezable tasks. On failure it thaws kernel threads only, leaving userspace cleanup to the caller. Thaw paths clear freezer globals, thaw workqueues and tasks under `tasklist_lock`, and schedule once to let thawed tasks run.

## Dependencies
- Freezer core state and helpers from `linux/freezer.h`.
- Task iteration under `tasklist_lock`.
- Workqueue freezer APIs: `freeze_workqueues_begin()`, `freeze_workqueues_busy()`, `show_freezable_workqueues()`, and `thaw_workqueues()`.
- Wakeup-event detection through `pm_wakeup_pending()`.
- OOM killer control and usermode-helper disable depth control.
- Tracepoints from `trace/events/power.h`.

## Integration Points
- `suspend.c` uses the wrappers in `power.h` to freeze and thaw during system suspend.
- `hibernate.c` calls these functions directly around snapshot and restore phases.
- `/sys/power/pm_freeze_timeout` in `main.c` exposes `freeze_timeout_msecs`.
- Diagnostic output feeds kernel logs and optional debug message behavior.

## Risks
- Tasks that fail to enter the refrigerator abort suspend or hibernation, and debug logs can be large because blocker tasks are dumped.
- Wakeup events abort freezing and are reported differently from hard freeze failures.
- `PF_SUSPEND_TASK` must be set only on the transition task and cleared on thaw; warnings catch leaks.
- OOM victims may not exit promptly, so OOM killer disable can fail and force a thaw.

## Test/Build Signals
- Build depends on freezer, scheduler, workqueue, OOM, and usermode-helper APIs.
- Runtime success logs include `Freezing user space processes completed` and `Restarting tasks: Done`.
- Failure tests can use an intentionally non-freezable task or a pending wakeup event to verify `-EBUSY` cleanup.
- PM suspend and hibernation integration tests exercise both userspace and kernel-thread freezer paths.
