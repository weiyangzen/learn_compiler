# Research: sources/llvm-project/libc/src/unistd/linux/rmdir.cpp

## Purpose
Implements the Linux backend for the LLVM libc `rmdir` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, rmdir, (const char *path))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the Linux syscall wrapper from `src/__support/OSUtil/linux/syscall_wrappers/rmdir.h`, returns the wrapper value on success, and maps wrapper errors to the libc errno contract.

## Dependencies
Direct includes are `src/unistd/rmdir.h`, `src/__support/OSUtil/linux/syscall_wrappers/rmdir.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.

## Integration Points
Connected to the declaration in `src/unistd/rmdir.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `rmdir`, including error-path tests that validate `libc_errno`.
