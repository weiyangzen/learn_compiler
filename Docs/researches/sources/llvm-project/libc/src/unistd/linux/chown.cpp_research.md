# Research: sources/llvm-project/libc/src/unistd/linux/chown.cpp

## Purpose
Implements the Linux backend for the LLVM libc `chown` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, chown, (const char *path, uid_t owner, gid_t group))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Chooses `SYS_chown` when available or `fchownat(AT_FDCWD, ...)` as a fallback, then returns 0 or `-1` with `libc_errno` set.

## Dependencies
Direct includes are `src/unistd/chown.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/fcntl_macros.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_chown`, `SYS_fchownat`.

## Integration Points
Connected to the declaration in `src/unistd/chown.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `chown`, including error-path tests that validate `libc_errno`.
