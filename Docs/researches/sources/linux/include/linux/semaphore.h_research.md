# Research: sources/linux/include/linux/semaphore.h

## Purpose
This header declares the generic kernel counting semaphore type and operations. It provides initialization macros and blocking/nonblocking acquire/release APIs implemented by kernel locking code.

## Important APIs/Data Structures
`struct semaphore` contains a raw spinlock, a count, a first-waiter pointer, and optionally a hung-task blocker `last_holder`. Macros include `__SEMAPHORE_INITIALIZER()` and `DEFINE_SEMAPHORE()`. APIs include `sema_init()`, `down()`, `down_interruptible()`, `down_killable()`, `down_trylock()`, `down_timeout()`, `up()`, and `sem_last_holder()`.

## Control Flow
Callers initialize a semaphore statically or with `sema_init()`. `down*()` paths decrement the count or block/wait according to interruptibility and timeout semantics. `up()` increments the count and wakes a waiter if present. Hung-task diagnostics can query the last holder when configured.

## Dependencies
The header includes `linux/list.h` and `linux/spinlock.h`, and uses lockdep initialization for runtime-created semaphores. Hung-task holder tracking is gated by `CONFIG_DETECT_HUNG_TASK_BLOCKER`.

## Integration Points
It integrates generic driver and subsystem synchronization with the kernel locking implementation in `kernel/locking/semaphore.c`, lockdep, and optional hung-task diagnostics.

## Risks
Unlike mutexes, semaphores have no ownership, so `up()` may be called by a different task; this is useful but can hide mismatched acquire/release bugs. Blocking `down()` variants must not be used in atomic context, while `down_trylock()` and `up()` may be used from interrupt context.

## Test/Build Signals
Build signals include lockdep and hung-task configurations. Runtime signals include lockdep reports, hung-task blocker attribution, timeout and signal-interrupt behavior, and absence of lost wakeups.
