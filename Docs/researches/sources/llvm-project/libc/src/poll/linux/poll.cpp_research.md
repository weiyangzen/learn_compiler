# Research: sources/llvm-project/libc/src/poll/linux/poll.cpp

## Purpose
This file implements Linux LLVM libc `poll` using the available kernel syscall interface. It provides the OS-specific body behind the generic `poll` alias.

## Important APIs/Data Structures
Important API is `LLVM_LIBC_FUNCTION(int, poll, (pollfd * fds, nfds_t nfds, int timeout))`. The data structures are `pollfd`, `nfds_t`, and `timespec` for the ppoll fallback conversion.

## Control Flow
Control flow prefers `SYS_poll` when available. If it is unavailable, nonnegative millisecond timeouts are converted to `timespec`, negative timeouts become a null pointer, and the code calls `SYS_ppoll` or `SYS_ppoll_time64`. Negative syscall returns are translated to `libc_errno` with `-1`; nonnegative returns are passed through.

## Dependencies
Direct includes: `src/poll/poll.h`, `hdr/types/nfds_t.h`, `hdr/types/struct_pollfd.h`, `hdr/types/struct_timespec.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `sys/syscall.h`. It depends on `syscall_impl`, syscall number headers, libc errno support, and LLVM libc type wrappers for poll-related types.

## Integration Points
`poll/linux/CMakeLists.txt` builds this object and `poll/CMakeLists.txt` exposes it through an OS-selected alias. It is the Linux endpoint for the public `src/poll/poll.h` declaration.

## Risks
Risk sits in syscall availability branches, timeout conversion overflow or precision expectations, and correct negative-return errno translation. Platform headers must expose at least one of `SYS_poll`, `SYS_ppoll`, or `SYS_ppoll_time64`.

## Test/Build Signals
Build signal is Linux target compilation with the expected syscall macros. Test signal should cover ready descriptors, zero timeout, negative timeout, invalid fds, and errno translation on syscall failures.

