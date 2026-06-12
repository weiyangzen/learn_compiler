# Research: sources/llvm-project/libc/src/unistd/linux/getcwd.cpp

## Purpose
Implements the Linux backend for the LLVM libc `getcwd` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(char *, getcwd, (char *buf, size_t size))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_getcwd` through `syscall_impl`, checks for negative/error returns, and maps failures to `libc_errno`.

## Dependencies
Direct includes are `src/unistd/getcwd.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/allocating_string_utils.h`, `src/__support/libc_errno.h`, `linux/limits.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_getcwd`.

## Integration Points
Connected to the declaration in `src/unistd/getcwd.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `getcwd`, including error-path tests that validate `libc_errno`.
