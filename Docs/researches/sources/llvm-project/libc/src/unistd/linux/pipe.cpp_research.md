# Research: sources/llvm-project/libc/src/unistd/linux/pipe.cpp

## Purpose
Implements the Linux backend for the LLVM libc `pipe` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, pipe, (int pipefd[2]))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Creates a pipe through the Linux syscall support path with no flags.

## Dependencies
Direct includes are `src/unistd/pipe.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/sanitizer.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_pipe`, `SYS_pipe2`.

## Integration Points
Connected to the declaration in `src/unistd/pipe.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `pipe`, including error-path tests that validate `libc_errno`.
