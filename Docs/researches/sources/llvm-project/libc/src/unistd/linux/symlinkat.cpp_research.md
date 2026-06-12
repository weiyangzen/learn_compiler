# Research: sources/llvm-project/libc/src/unistd/linux/symlinkat.cpp

## Purpose
Implements the Linux backend for the LLVM libc `symlinkat` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, symlinkat, (const char *path1, int fd, const char *path2))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_symlinkat` through `syscall_impl`, checks for negative/error returns, and maps failures to `libc_errno`.

## Dependencies
Direct includes are `src/unistd/symlinkat.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/fcntl_macros.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_symlinkat`.

## Integration Points
Connected to the declaration in `src/unistd/symlinkat.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `symlinkat`, including error-path tests that validate `libc_errno`.
