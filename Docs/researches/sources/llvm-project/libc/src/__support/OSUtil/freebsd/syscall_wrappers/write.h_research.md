# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/write.h

## Purpose
Wraps the FreeBSD `write` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::write(int fd, const void *buf, size_t count)` returning `ErrorOr<ssize_t>`.

## Control Flow
It calls `SYS_write`, converts syscall errors into `Error`, and returns the byte count on success.

## Dependencies
It depends on `ssize_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
FreeBSD stderr and file output helpers use this wrapper.

## Risks
Short writes are successful and not retried. Callers that need full writes must loop.

## Test/Build Signals
Tests should cover normal writes, invalid fd errors, and short-write handling by callers.
