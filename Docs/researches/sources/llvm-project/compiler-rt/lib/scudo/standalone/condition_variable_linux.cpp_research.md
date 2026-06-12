# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/condition_variable_linux.cpp

## Purpose
`condition_variable_linux.cpp` implements Scudo’s Linux condition variable using futex syscalls and an atomic counter.

## Important APIs/data structures
It defines `ConditionVariableLinux::notifyAllImpl` and `ConditionVariableLinux::waitImpl`. The implementation uses `Counter` as the futex word and `LastNotifyAll` to suppress redundant wakes.

## Control flow
`notifyAllImpl` increments `Counter`, wakes all futex waiters if the previous counter was not already notified, and records the new notification value. `waitImpl` increments `Counter`, unlocks the associated `HybridMutex`, waits on the futex while `Counter` equals the expected value, then reacquires the mutex.

## Dependencies
It depends on `condition_variable_linux.h`, `atomic_helpers.h`, Linux futex constants, `syscall`, and `platform.h` gating through `SCUDO_LINUX`.

## Integration points
This file backs the platform-specific condition-variable class included by `condition_variable.h`. It interoperates with `HybridMutex`, whose Linux implementation is also futex-based.

## Risks
The TODO notes that waiters are woken while the notifying thread still holds the mutex, so awakened threads may immediately block again. Futex use depends on precise counter sequencing; lost-wake bugs would be severe.

## Test/build signals
Only Linux builds compile this implementation. Synchronization stress tests and allocator paths that use condition variables under contention are the relevant validation signals.
