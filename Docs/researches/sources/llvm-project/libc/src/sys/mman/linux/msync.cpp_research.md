# Research: sources/llvm-project/libc/src/sys/mman/linux/msync.cpp

## Purpose
Implements the libc `msync` entrypoint; it flushes mapping changes according to flags.

## Important APIs/Data Structures
- `msync(void *addr, size_t len, int flags) -> int` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The entrypoint calls the corresponding Linux syscall wrapper, checks the returned result object or syscall return value, stores failures in `libc_errno`, and returns the libc success/error sentinel expected by the public API.
- Writes `libc_errno` on failing syscall/support-wrapper paths.

## Dependencies
- local/support headers: `src/sys/mman/msync.h`, `src/__support/OSUtil/syscall.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`; system/toolchain headers: `sys/syscall.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `msync` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Error mapping must match Linux and libc conventions exactly, especially `libc_errno`, negative syscall returns, and sentinel return values.

## Test/Build Signals
- Build signal is successful inclusion in the Linux libc syscall target for this entrypoint.
- Runtime tests should exercise successful syscalls and failure paths that verify `libc_errno` and return sentinels.

## Source Facts
- source lines: 26; direct includes: 5; defined entrypoints: msync.
