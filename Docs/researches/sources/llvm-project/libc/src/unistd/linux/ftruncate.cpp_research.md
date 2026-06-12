# Research: sources/llvm-project/libc/src/unistd/linux/ftruncate.cpp

## Purpose
Implements the Linux backend for the LLVM libc `ftruncate` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(int, ftruncate, (int fd, off_t len))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls `SYS_ftruncate`, `SYS_ftruncate64` through `syscall_impl`, checks for negative/error returns, and maps failures to `libc_errno`.

## Dependencies
Direct includes are `src/unistd/ftruncate.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `hdr/stdint_proxy.h`, `hdr/unistd_macros.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. Referenced syscall numbers include `SYS_ftruncate`, `SYS_ftruncate64`.

## Integration Points
Connected to the declaration in `src/unistd/ftruncate.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `ftruncate`, including error-path tests that validate `libc_errno`.
