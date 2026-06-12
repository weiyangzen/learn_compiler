# Research: sources/llvm-project/libc/src/unistd/linux/pwrite.cpp

## Purpose
Implements the Linux backend for the LLVM libc `pwrite` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(ssize_t, pwrite, (int fd, const void *buf, size_t count, off_t offset))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the positioned write syscall wrapper, preserving file offset semantics and errno propagation.

## Dependencies
Direct includes are `src/unistd/pwrite.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/stdint_proxy.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_pwrite64`.

## Integration Points
Connected to the declaration in `src/unistd/pwrite.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `pwrite`, including error-path tests that validate `libc_errno`.
