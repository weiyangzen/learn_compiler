# Research: sources/linux/include/uapi/linux/ntsync.h

## Purpose
This header defines the ioctl ABI for Linux kernel emulation of Windows NT synchronization primitives. It exposes creation, wait, update, and read operations for semaphores, mutexes, and events.

## Important APIs/Data Structures
`struct ntsync_sem_args`, `struct ntsync_mutex_args`, and `struct ntsync_event_args` describe initial or current state for semaphore, mutex, and event objects. `struct ntsync_wait_args` describes timeout, object array pointer, count, selected index, flags, owner, and alert object. `NTSYNC_MAX_WAIT_COUNT` caps wait sets at 64. Ioctls include `NTSYNC_IOC_CREATE_SEM`, `NTSYNC_IOC_WAIT_ANY`, `NTSYNC_IOC_WAIT_ALL`, `NTSYNC_IOC_CREATE_MUTEX`, `NTSYNC_IOC_CREATE_EVENT`, release/unlock/kill/set/reset/pulse/read operations, and `NTSYNC_WAIT_REALTIME`.

## Control Flow
Userspace creates synchronization objects through creation ioctls, receiving object file descriptors from the driver implementation. It then performs wait-any or wait-all operations with an array of object descriptors and optional timeout semantics. Object-specific ioctls mutate state, such as semaphore release, mutex unlock/kill, or event set/reset/pulse, and read ioctls snapshot current state.

## Dependencies
The header includes `<linux/types.h>` and uses ioctl encoding macros from the broader UAPI environment. All public fields are fixed-width integers.

## Integration Points
The ABI is aimed at compatibility runtimes that need NT-style synchronization behavior, such as Windows application compatibility layers. It integrates through device file descriptors and ioctl calls rather than POSIX futex APIs.

## Risks
Wait argument pointers and counts must be validated carefully by consumers and driver code. Timeout interpretation changes when `NTSYNC_WAIT_REALTIME` is set. Owner IDs are userspace-provided values and must remain consistent across mutex operations. Pulsed event semantics are subtle and easy for tests to miss.

## Test/Build Signals
Build tests should ensure ioctl macros compile and struct layouts match expected UAPI sizes. Runtime tests should cover create/read pairs, wait-any index reporting, wait-all behavior, max wait count rejection, timeout behavior, and state transitions for semaphores, mutexes, and manual or auto events.
