# Research: sources/llvm-project/libc/src/unistd/linux/readlink.cpp

## Purpose
Implements the Linux backend for the LLVM libc `readlink` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(ssize_t, readlink, (const char *__restrict path, char *__restrict buf, size_t bufsize))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls readlink syscall support to fill a byte buffer without appending a terminator.

## Dependencies
Direct includes are `src/unistd/readlink.h`, `src/__support/OSUtil/linux/syscall_wrappers/readlink.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.

## Integration Points
Connected to the declaration in `src/unistd/readlink.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `readlink`, including error-path tests that validate `libc_errno`.
