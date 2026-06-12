# Research: sources/llvm-project/libc/src/__support/threads/unix_mutex.h

## Purpose
Builds POSIX-like mutex semantics on top of `RawMutex`, including recursive and error-checking behavior.

## Important APIs/Data Structures
`Mutex` privately inherits `RawMutex` and stores bitfield attributes for priority inheritance, recursion, robustness, process sharing, and error checking. It tracks `owner` TID and recursive `lock_count`.

## Control Flow
`lock_impl()` handles recursive reentry, detects error-checking self-deadlock, runs a supplied lock routine, then records ownership when needed. `unlock()` validates ownership for recursive/error-checking modes, decrements recursion, clears owner, and delegates final release to `RawMutex`. `can_be_requeued()` identifies simple private mutexes eligible for condition-variable futex requeue.

## Dependencies
Depends on pid/size types, atomics, optional, assertions, optimization macros, `identifier.h`, `mutex_common.h`, and `raw_mutex.h`.

## Integration Points
Selected by `mutex.h` for Linux and Apple platform mode. Used by condition variables, fork callbacks, barriers, TSS managers, and public mutex APIs.

## Risks
Priority inheritance, robust, and shared/recursive combinations are marked TODO or partial. Ownership tracking depends on accurate TID caching. Requeue eligibility must stay conservative to avoid corrupting special mutex modes.

## Test/Build Signals
Tests should cover normal, try, timed, recursive overflow, error-checking deadlock, unlock without ownership, process-shared futex path, and condition-variable requeue eligibility.
