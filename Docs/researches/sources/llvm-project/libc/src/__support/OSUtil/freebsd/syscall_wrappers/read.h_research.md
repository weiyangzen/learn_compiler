# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/read.h

## Purpose
Wraps the FreeBSD `read` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::read(int fd, void *buf, size_t count)` returning `ErrorOr<ssize_t>`.

## Control Flow
It calls `SYS_read`, returns an `Error` for syscall errors, otherwise returns the byte count.

## Dependencies
It depends on `ssize_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
FreeBSD I/O implementations can use this wrapper for fd reads.

## Risks
Short reads and EOF are successful results and must be interpreted by callers. The wrapper does not retry EINTR.

## Test/Build Signals
Tests should cover normal reads, EOF, invalid fd errors, and interrupted syscall behavior where possible.
