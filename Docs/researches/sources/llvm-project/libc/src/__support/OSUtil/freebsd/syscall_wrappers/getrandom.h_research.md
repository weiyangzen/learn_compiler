# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/getrandom.h

## Purpose
Wraps the FreeBSD `getrandom` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::getrandom(void *buf, size_t buflen, unsigned int flags)` returning `ErrorOr<ssize_t>`.

## Control Flow
It calls `syscall_impl(SYS_getrandom, buf, buflen, flags)` and converts `is_error` to `Error`.

## Dependencies
It depends on `ssize_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
Randomness or entropy consumers can use this wrapper in FreeBSD builds.

## Risks
Partial reads are valid syscall behavior and must be handled by callers. Availability depends on FreeBSD version exposing `SYS_getrandom`.

## Test/Build Signals
Tests should cover successful entropy reads, partial reads where possible, invalid buffer errors, and unavailable syscall builds.
