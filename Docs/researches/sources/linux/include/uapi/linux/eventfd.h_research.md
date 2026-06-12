# Research: sources/linux/include/uapi/linux/eventfd.h

## Purpose
This small UAPI header defines flags for the `eventfd` and `eventfd2` interfaces. It maps eventfd-specific behavior onto generic file descriptor flags where appropriate.

## Important APIs/Data Structures
The public constants are `EFD_SEMAPHORE`, `EFD_CLOEXEC`, and `EFD_NONBLOCK`. `EFD_SEMAPHORE` changes read semantics to decrement by one, while `EFD_CLOEXEC` and `EFD_NONBLOCK` alias `O_CLOEXEC` and `O_NONBLOCK`.

## Control Flow
There is no control flow in the header. Runtime control is provided by the syscall implementation: these bits are passed by userspace at descriptor creation and affect later read/write and exec behavior.

## Dependencies
The header includes `linux/fcntl.h` for the open-file flag definitions used by `EFD_CLOEXEC` and `EFD_NONBLOCK`.

## Integration Points
It is used by event loops, notification mechanisms, io_uring, KVM, VFIO, and many kernel/user interfaces that accept eventfd descriptors for signaling.

## Risks
Because two constants alias generic `O_*` flags, architecture-specific fcntl definitions must remain compatible. New eventfd flags would need to avoid colliding with existing open flags accepted by `eventfd2`.

## Test/Build Signals
Build signal is simple inclusion in userspace or kernel UAPI compilation. Behavioral tests should create eventfds with each flag and verify semaphore reads, close-on-exec state, and nonblocking `EAGAIN` behavior.
