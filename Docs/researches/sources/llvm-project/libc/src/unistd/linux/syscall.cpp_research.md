# Research: sources/llvm-project/libc/src/unistd/linux/syscall.cpp

## Purpose
Implements the Linux backend for the LLVM libc `__llvm_libc_syscall` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(long, __llvm_libc_syscall, (long number, long arg1, long arg2, long arg3, long arg4, long arg5, long arg6))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Implements the variadic raw syscall entrypoint by forwarding up to six arguments to `syscall_impl` and returning the raw result.

## Dependencies
Direct includes are `src/unistd/syscall.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `stdarg.h`.

## Integration Points
Connected to the declaration in `src/unistd/__llvm_libc_syscall.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `__llvm_libc_syscall`, including error-path tests that validate `libc_errno`.
