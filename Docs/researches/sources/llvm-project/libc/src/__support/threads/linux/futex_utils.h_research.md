# Research: sources/llvm-project/libc/src/__support/threads/linux/futex_utils.h

## Purpose
Wraps the Linux futex syscall behind a small atomic word class used by libc synchronization primitives.

## Important APIs/Data Structures
`Futex` derives from `cpp::Atomic<FutexWordType>` and provides `wait`, `notify_one`, `notify_all`, and `requeue_to`. It uses `internal::AbsTimeout` for absolute timeout support.

## Control Flow
`wait()` first checks the atomic value, then calls `FUTEX_WAIT_BITSET` or private equivalent, optionally ORing `FUTEX_CLOCK_REALTIME`. It retries on `EINTR`, returns errors as `ErrorOr`, and otherwise returns syscall result. Wake and requeue methods directly call futex wake/requeue syscalls and translate negative returns to positive errno values.

## Dependencies
Depends on libc atomics, optional/error wrappers, syscall support, Linux futex/errno headers, `futex_word.h`, and `AbsTimeout`.

## Integration Points
Used by raw mutexes, condition variables, rwlocks, callonce, and Linux thread clear-tid waiting.

## Risks
Correct shared/private operation selection is critical. `wait()` uses absolute bitset waits, so timeout clock flags must match the timeout object. Requeue support has portability and kernel-behavior dependencies.

## Test/Build Signals
Tests should cover value mismatch immediate return, timeout, interrupt retry, private and shared wake, wake-all, compare and non-compare requeue, and errno translation.
