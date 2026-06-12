# Research: sources/llvm-project/libc/src/unistd/linux/fork.cpp

## Purpose
Implements the Linux backend for the LLVM libc `fork` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(pid_t, fork, (void))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Runs pre-fork callbacks, invokes `fork` or architecture clone fallback, updates thread identity in the child, runs parent/child callbacks, and propagates syscall failure through `libc_errno`.

## Dependencies
Direct includes are `src/unistd/fork.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/threads/fork_callbacks.h`, `src/__support/threads/identifier.h`, `src/__support/threads/thread.h`, `src/__support/libc_errno.h` and additional local headers. Referenced syscall numbers include `SYS_clone`, `SYS_fork`, `SYS_gettid`.

## Integration Points
Connected to the declaration in `src/unistd/fork.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `fork`, including error-path tests that validate `libc_errno`.
