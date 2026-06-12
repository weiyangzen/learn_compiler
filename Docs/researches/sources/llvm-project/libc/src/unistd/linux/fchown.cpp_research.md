# Research: sources/llvm-project/libc/src/unistd/linux/fchown.cpp

## Purpose
Implements the Linux backend for the LLVM libc `fchown` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, fchown, (int fildes, uid_t owner, gid_t group))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_fchown` with fd, owner, and group, returning 0 or setting `libc_errno` on syscall error.

## Dependencies
Direct includes are `src/unistd/fchown.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/types/gid_t.h`, `hdr/types/uid_t.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_fchown`.

## Integration Points
Connected to the declaration in `src/unistd/fchown.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `fchown`, including error-path tests that validate `libc_errno`.
