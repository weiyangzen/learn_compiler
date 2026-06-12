# Research: sources/linux/kernel/locking/Makefile

## Purpose
This Makefile controls which kernel locking primitives, debug modules, tests, and instrumentation helpers are built.

## Important APIs and Data Structures
There are no C APIs, but important build variables include `KCOV_INSTRUMENT := n`, `CONTEXT_ANALYSIS_*`, sanitizer disables for lockdep, ftrace flag removal for selected debug files, and conditional `obj-*` entries for mutexes, semaphores, rwsems, spinlocks, lockdep, rtmutexes, qspinlock, qrwlock, torture/selftests, and lock event counters.

## Control Flow
Build flow always includes `mutex.o`, `semaphore.o`, `rwsem.o`, and `percpu-rwsem.o`. Other objects are selected by config symbols such as `CONFIG_DEBUG_IRQFLAGS`, `CONFIG_LOCKDEP`, `CONFIG_SMP`, `CONFIG_QUEUED_SPINLOCKS`, `CONFIG_RT_MUTEXES`, `CONFIG_PREEMPT_RT`, and `CONFIG_LOCK_EVENT_COUNTS`.

## Dependencies
The file depends on Kconfig symbols from the locking, tracing, sanitizer, PREEMPT_RT, and proc/debug subsystems. The ftrace removal block depends on `CONFIG_FUNCTION_TRACER`.

## Integration Points
It determines whether `irqflag-debug.c`, `lock_events.c`, and many adjacent locking implementation files enter the kernel image. It also constrains instrumentation to avoid recursive lockdep or sanitizer interactions.

## Risks
Locking code is low-level and instrumentation-sensitive. Enabling tracing or sanitizers on lockdep paths can cause recursion or severe overhead, hence explicit disables. Duplicate object selection, such as `spinlock.o` under multiple configs, relies on kbuild handling.

## Test/Build Signals
Useful signals are successful builds across SMP/non-SMP, LOCKDEP, PREEMPT_RT, DEBUG_SPINLOCK, LOCK_EVENT_COUNTS, and torture/selftest configs. Runtime lockdep recursion or tracing warnings would suggest build-flag regressions.
