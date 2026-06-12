# Research: sources/llvm-project/libc/src/unistd/linux/lseek.cpp

## Purpose
Implements the Linux backend for the LLVM libc `lseek` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(off_t, lseek, (int fd, off_t offset, int whence))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the Linux seek syscall wrapper with fd, offset, and whence, returning the resulting `off_t` or `-1` on error.

## Dependencies
Direct includes are `src/unistd/lseek.h`, `src/__support/OSUtil/linux/syscall_wrappers/lseek.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.

## Integration Points
Connected to the declaration in `src/unistd/lseek.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `lseek`, including error-path tests that validate `libc_errno`.
