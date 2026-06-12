# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/munmap.h

## Purpose
Wraps the FreeBSD `munmap` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::munmap(void *addr, size_t size)` returning `ErrorOr<int>`.

## Control Flow
It calls `SYS_munmap` with the address cast to long and maps `is_error` to `Error`.

## Dependencies
It depends on `size_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
Memory mapping code pairs this wrapper with `mmap`.

## Risks
No validation is performed before the syscall. Callers must not use unmapped memory after success.

## Test/Build Signals
Tests should unmap a successful mapping and verify errors for invalid ranges.
