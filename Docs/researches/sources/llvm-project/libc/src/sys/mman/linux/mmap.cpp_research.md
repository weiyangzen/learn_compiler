# Research: sources/llvm-project/libc/src/sys/mman/linux/mmap.cpp

## Purpose
Implements the libc `mmap` entrypoint; it maps memory with Linux mmap wrappers and returns MAP_FAILED on error.

## Important APIs/Data Structures
- `mmap(void *addr, size_t size, int prot, int flags, int fd, off_t offset) -> void *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The entrypoint calls the corresponding Linux syscall wrapper, checks the returned result object or syscall return value, stores failures in `libc_errno`, and returns the libc success/error sentinel expected by the public API.
- Writes `libc_errno` on failing syscall/support-wrapper paths.
- Returns `MAP_FAILED` for failed mapping operations.

## Dependencies
- local/support headers: `src/sys/mman/mmap.h`, `hdr/sys_mman_macros.h`, `src/__support/OSUtil/linux/syscall_wrappers/mmap.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `mmap` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Error mapping must match Linux and libc conventions exactly, especially `libc_errno`, negative syscall returns, and sentinel return values.

## Test/Build Signals
- Build signal is successful inclusion in the Linux libc syscall target for this entrypoint.
- Runtime tests should exercise successful syscalls and failure paths that verify `libc_errno` and return sentinels.

## Source Facts
- source lines: 30; direct includes: 6; defined entrypoints: mmap.
