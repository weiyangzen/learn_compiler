# Research: sources/llvm-project/libc/src/unistd/linux/read.cpp

## Purpose
Implements the Linux backend for the LLVM libc `read` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(ssize_t, read, (int fd, void *buf, size_t count))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the Linux read syscall wrapper and returns bytes read or `-1` with `libc_errno` set.

## Dependencies
Direct includes are `src/unistd/read.h`, `src/__support/OSUtil/linux/syscall_wrappers/read.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/sanitizer.h`.

## Integration Points
Connected to the declaration in `src/unistd/read.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `read`, including error-path tests that validate `libc_errno`.
