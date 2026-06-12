# Research: sources/linux/include/linux/signalfd.h

## Purpose
`signalfd.h` declares the kernel hooks used to notify signalfd waiters when a task receives a signal and to clean up signalfd state attached to a signal handler structure.

## Important APIs/data structures
- `signalfd_notify(struct task_struct *tsk, int sig)` wakes the task's `sighand->signalfd_wqh` waitqueue when signalfd support is enabled and waiters are active.
- `signalfd_cleanup(struct sighand_struct *sighand)` is declared for enabled builds and stubbed for disabled builds.
- The header includes the UAPI signalfd definitions and `linux/sched/signal.h`.

## Control flow
When signal delivery code enqueues or notices a signal relevant to a task, it can call `signalfd_notify()`. The helper first checks `waitqueue_active()` and then wakes the signalfd waitqueue. When a signal handler structure is torn down, `signalfd_cleanup()` handles associated signalfd cleanup. With `CONFIG_SIGNALFD` disabled, both paths compile away.

## Dependencies
The header depends on `CONFIG_SIGNALFD`, `struct task_struct`, `struct sighand_struct`, waitqueue helpers, and UAPI signalfd structures.

## Integration points
It links the signal subsystem to file-descriptor based signal consumption. The waitqueue lives in `sighand_struct`, so signalfd readiness is tied to shared signal-handler state.

## Risks
The `sig` parameter is unused by the inline notifier, so filtering must happen elsewhere. The active-waitqueue check is an optimization and must be safe with concurrent waitqueue changes. Disabled builds provide no notification behavior, so callers must not depend on side effects.

## Test/build signals
Build signals include `CONFIG_SIGNALFD=y/n`. Runtime tests should cover signalfd polling/read wakeups after signal delivery, cleanup when signal handler state exits, shared sighand behavior across threads, and no-op compilation when signalfd is disabled.
