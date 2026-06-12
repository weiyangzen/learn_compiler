# Research: sources/linux/include/linux/resume_user_mode.h

## Purpose
This header defines helpers for work that must run just before a task returns to user mode. It sets `TIF_NOTIFY_RESUME` and implements the common `resume_user_mode_work` sequence.

## Important APIs/data structures
`set_notify_resume(struct task_struct *task)` sets the notify-resume thread flag and kicks the task if newly set. `resume_user_mode_work(struct pt_regs *regs)` clears the flag, runs pending task work, drops cached key references when configured, handles memcg over-high throttling, blkcg throttling, and rseq slowpath handling.

## Control flow
Producers call `set_notify_resume` to request return-to-user handling. Architecture return paths detect the flag, clear it before calling `resume_user_mode_work`, and the helper runs pending subsystems. If the flag is set again asynchronously, the arch path calls it again before user return.

## Dependencies
It includes scheduler, task_work, memcontrol, rseq, and blk-cgroup headers. Optional key-cache logic depends on `CONFIG_KEYS_REQUEST_CACHE`.

## Integration points
It integrates architecture exit-to-user-mode code with task work, memory control throttling, block cgroup throttling, key cleanup, and restartable sequences.

## Risks
Ordering and barriers matter: the memory barrier pairs with task work enqueueing. Missing this path can skip required user-return work. Callers must provide valid user-mode registers for rseq handling.

## Test/build signals
Signals include task_work execution before user return, rseq tests, memcg/blkcg throttle behavior, key-cache cleanup builds, and architecture return-path coverage.
