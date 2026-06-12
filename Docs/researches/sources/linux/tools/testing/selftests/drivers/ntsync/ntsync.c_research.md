# Research: sources/linux/tools/testing/selftests/drivers/ntsync/ntsync.c

## Purpose
Comprehensive unit and concurrency tests for the `/dev/ntsync` Windows-style synchronization primitive UAPI.

## Important APIs/Data Structures
`NTSYNC_IOC_CREATE_SEM`, `NTSYNC_IOC_SEM_READ/RELEASE`, `NTSYNC_IOC_CREATE_MUTEX`, `NTSYNC_IOC_MUTEX_READ/UNLOCK/KILL`, `NTSYNC_IOC_CREATE_EVENT`, `NTSYNC_IOC_EVENT_READ/SET/RESET/PULSE`, `NTSYNC_IOC_WAIT_ANY`, `NTSYNC_IOC_WAIT_ALL`, `pthread_create`, and the kselftest harness.

## Control Flow
Helper wrappers read and mutate semaphore, mutex, and event state, and `wait_objs` issues absolute-timeout wait ioctls. Tests validate semaphore bounds, recursive mutex ownership and owner-death, manual and auto-reset events, wait-any and wait-all selection semantics, duplicate object handling, wakeups from separate threads, alert-event behavior, object close while waiting, and a stress loop where multiple threads repeatedly acquire and release a shared mutex.

## Dependencies
Requires `/dev/ntsync`, kernel UAPI header `linux/ntsync.h`, pthreads, monotonic clock support, and appropriate device access permissions.

## Integration Points
Exercises the ntsync driver UAPI from user space and encodes expected errno/state transitions for synchronization primitives.

## Risks
Thread timing uses short 100 ms joins in wake tests; overloaded systems may be noisy. The tests depend on exact errno contracts such as `ETIMEDOUT`, `EOVERFLOW`, `EOWNERDEAD`, and `EINVAL`.

## Test/Build Signals
Kselftest harness assertions report each `TEST`; build comes from the accompanying Makefile and runtime skip is implicit only if opening `/dev/ntsync` fails an assertion.
