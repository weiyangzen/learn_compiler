# Research: sources/llvm-project/libc/src/unistd/linux/pipe2.cpp

## Purpose
Implements the Linux backend for the LLVM libc `pipe2` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, pipe2, (int pipefd[2], int flags))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Creates a pipe through the Linux syscall support path with caller-provided flags.

## Dependencies
Direct includes are `src/unistd/pipe2.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_pipe2`.

## Integration Points
Connected to the declaration in `src/unistd/pipe2.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `pipe2`, including error-path tests that validate `libc_errno`.
