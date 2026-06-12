# Research: sources/linux/include/linux/completion.h

## Purpose
Declares the kernel completion primitive, a one-shot or reusable event used for synchronization between tasks and asynchronous work.

## Important APIs/Data Structures
`struct completion` contains a `done` counter and an `swait_queue_head` wait queue. Initialization helpers include `COMPLETION_INITIALIZER`, `DECLARE_COMPLETION()`, `DECLARE_COMPLETION_ONSTACK()`, `init_completion()`, and `reinit_completion()`. Wait APIs include blocking, interruptible, killable, IO, state-specific, timeout, and try-wait variants. Signal APIs are `complete()`, `complete_on_current_cpu()`, and `complete_all()`.

## Control Flow
Waiters sleep on the simple wait queue until a completion producer increments or saturates `done`. `reinit_completion()` resets only the `done` field, preserving the queue head. Lockdep-specific on-stack initializers use a non-constant initialization path.

## Dependencies
The header depends on `linux/swait.h` and completion implementations in scheduler code. Lockdep changes the on-stack declaration path but not the public API shape.

## Integration Points
Completions are used by drivers, firmware loading, workqueue coordination, module teardown, and any subsystem needing task sleep until an asynchronous event completes.

## Risks
Reinitializing a completion while waiters still exist can lose wakeups. Using `complete()` when multiple waiters require release, or `complete_all()` without later `reinit_completion()`, can change synchronization semantics. On-stack completions must use the on-stack macro for lockdep correctness.

## Test/Build Signals
Build with and without `CONFIG_LOCKDEP`. Runtime tests should cover single waiter, multiple waiters with `complete_all()`, timeout paths, interruptible/killable waits, and reuse after `reinit_completion()`.
