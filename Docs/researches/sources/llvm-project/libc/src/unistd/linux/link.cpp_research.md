# Research: sources/llvm-project/libc/src/unistd/linux/link.cpp

## Purpose
Implements the Linux backend for the LLVM libc `link` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, link, (const char *path1, const char *path2))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_link`, `SYS_linkat` through `syscall_impl`, checks for negative/error returns, and maps failures to `libc_errno`.

## Dependencies
Direct includes are `src/unistd/link.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `hdr/fcntl_macros.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_link`, `SYS_linkat`.

## Integration Points
Connected to the declaration in `src/unistd/link.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `link`, including error-path tests that validate `libc_errno`.
