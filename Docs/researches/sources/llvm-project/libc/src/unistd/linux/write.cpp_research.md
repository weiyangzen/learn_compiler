# Research: sources/llvm-project/libc/src/unistd/linux/write.cpp

## Purpose
Implements the Linux backend for the LLVM libc `write` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(ssize_t, write, (int fd, const void *buf, size_t count))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the Linux syscall wrapper from `src/__support/OSUtil/linux/syscall_wrappers/write.h`, returns the wrapper value on success, and maps wrapper errors to the libc errno contract.

## Dependencies
Direct includes are `src/unistd/write.h`, `src/__support/OSUtil/linux/syscall_wrappers/write.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.

## Integration Points
Connected to the declaration in `src/unistd/write.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `write`, including error-path tests that validate `libc_errno`.
