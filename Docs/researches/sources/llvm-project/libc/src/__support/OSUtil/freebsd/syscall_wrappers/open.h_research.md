# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/open.h

## Purpose
Wraps the FreeBSD `open` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::open(const char *path, int flags, mode_t mode_flags)` returning `ErrorOr<int>`.

## Control Flow
It calls `SYS_open` with the path, flags, and mode, then converts `is_error` into `Error`.

## Dependencies
It depends on `mode_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
FreeBSD file support can use this wrapper to acquire file descriptors.

## Risks
The wrapper does not provide `openat`; callers needing dirfd-relative behavior need another path. Mode is always passed, even if not required by flags.

## Test/Build Signals
Tests should open existing files, create files, and verify missing path and permission errors.
