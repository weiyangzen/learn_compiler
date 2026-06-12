# Research: sources/llvm-project/libc/src/__support/threads/darwin/futex_utils.h

## Purpose
Implements the libc futex abstraction on Darwin using `os_sync_wait_on_address` and wake-by-address APIs.

## Important APIs/Data Structures
Defines `FutexWordType` as `uint32_t`, `FutexErrnoProtect` to preserve libSystem errno, and `Futex` as an atomic word with `wait`, `notify_one`, `notify_all`, and unsupported `requeue_to`.

## Control Flow
`wait()` checks the atomic value before sleeping, optionally converts the absolute timeout into nanoseconds for the Darwin API, retries on interrupt or fault, maps timeout to `ETIMEDOUT`, and returns success otherwise. Wake functions select shared or private flags and call the appropriate Darwin wake primitive.

## Dependencies
Depends on errno macros, libc atomics, optional/error wrappers, `AbsTimeout`, time conversion helpers, units, and Darwin `<os/os_sync_wait_on_address.h>`.

## Integration Points
Used through generic `threads/futex_utils.h` by raw mutexes, condition variables, and other futex-backed synchronization code on Darwin.

## Risks
`requeue_to()` always returns `ENOSYS`, so callers must handle fallback wake paths. Timeout clock assumptions are noted in the code and may be a semantic mismatch. Errno preservation is critical because Darwin APIs communicate some status through libSystem errno.

## Test/Build Signals
Darwin tests should cover wait/notify with private and shared flags, timeout behavior, errno preservation, and condition-variable paths that hit requeue fallback.
