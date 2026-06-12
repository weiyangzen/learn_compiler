# Research: sources/llvm-project/libc/src/unistd/linux/linkat.cpp

## Purpose
Implements the Linux backend for the LLVM libc `linkat` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, linkat, (int fd1, const char *path1, int fd2, const char *path2, int flags))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_linkat` through `syscall_impl`, checks for negative/error returns, and maps failures to `libc_errno`.

## Dependencies
Direct includes are `src/unistd/linkat.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/fcntl_macros.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_linkat`.

## Integration Points
Connected to the declaration in `src/unistd/linkat.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `linkat`, including error-path tests that validate `libc_errno`.
