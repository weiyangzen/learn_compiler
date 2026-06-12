# Research: sources/llvm-project/libc/src/sys/epoll/linux/epoll_pwait2.cpp

## Purpose
Implements the libc `epoll_pwait2` entrypoint; it waits for epoll events with a timespec timeout and optional signal mask.

## Important APIs/Data Structures
- `epoll_pwait2(int epfd, struct epoll_event *events, int maxevents, const struct timespec *timeout, const sigset_t *sigmask) -> int` is defined with `LLVM_LIBC_FUNCTION`.
- Important types/templates/macros include: `epoll_event`, `timespec`.

## Control Flow
- The entrypoint calls the corresponding Linux syscall wrapper, checks the returned result object or syscall return value, stores failures in `libc_errno`, and returns the libc success/error sentinel expected by the public API.
- Writes `libc_errno` on failing syscall/support-wrapper paths.

## Dependencies
- local/support headers: `src/sys/epoll/epoll_pwait2.h`, `hdr/signal_macros.h`, `hdr/types/sigset_t.h`, `hdr/types/struct_epoll_event.h`, `hdr/types/struct_timespec.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/sanitizer.h`; system/toolchain headers: `sys/syscall.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `epoll_pwait2` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Error mapping must match Linux and libc conventions exactly, especially `libc_errno`, negative syscall returns, and sentinel return values.

## Test/Build Signals
- Build signal is successful inclusion in the Linux libc syscall target for this entrypoint.
- Runtime tests should exercise successful syscalls and failure paths that verify `libc_errno` and return sentinels.

## Source Facts
- source lines: 45; direct includes: 11; defined entrypoints: epoll_pwait2.
