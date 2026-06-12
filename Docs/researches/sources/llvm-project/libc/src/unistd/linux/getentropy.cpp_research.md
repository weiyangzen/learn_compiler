# Research: sources/llvm-project/libc/src/unistd/linux/getentropy.cpp

## Purpose
Implements the Linux backend for the LLVM libc `getentropy` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, getentropy, (void *buffer, size_t length))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Fills the caller buffer using the Linux entropy syscall support path and enforces error reporting through `libc_errno`.

## Dependencies
Direct includes are `src/unistd/getentropy.h`, `hdr/errno_macros.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_getrandom`.

## Integration Points
Connected to the declaration in `src/unistd/getentropy.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `getentropy`, including error-path tests that validate `libc_errno`.
