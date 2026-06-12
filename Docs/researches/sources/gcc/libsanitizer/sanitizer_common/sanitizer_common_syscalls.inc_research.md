# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_syscalls.inc

## Purpose
This include defines the common pre- and post-syscall annotation layer for Linux sanitizer runtimes. Its role is to describe how hundreds of syscalls move data across the kernel boundary so each tool can mark user memory, file-descriptor state, fork semantics, and blocking sections consistently.

## Important APIs/Data Structures
The include defines the public macro-based hook surface `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` via `PRE_SYSCALL` and `POST_SYSCALL`. It also declares kernel ABI mirror structs such as `sanitizer_kernel_iovec`, `sanitizer_kernel_msghdr`, `sanitizer_kernel_mmsghdr`, `sanitizer_kernel_timespec`, `sanitizer_kernel_timeval`, `sanitizer_kernel_rusage`, `sanitizer_kernel_sockaddr`, and `sanitizer_kernel_open_how`. The file contains roughly 351 `PRE_SYSCALL(...)` handlers plus matching post hooks.

## Control Flow
For each syscall, the pre-hook marks buffers the kernel will read or write and triggers auxiliary hooks such as `COMMON_SYSCALL_FD_CLOSE` or `COMMON_SYSCALL_PRE_FORK`. The post-hook then sizes the actual result and marks written regions initialized, updates descriptor visibility, or ends blocking sections. Deep-buffer syscalls such as `recvmsg`, `recvmmsg`, `readv`, `accept`, `epoll_wait`, `pselect6`, and `ppoll` walk nested structures, while lifecycle calls such as `close`, `open`, `dup*`, `fork`, and `vfork` route through the descriptor and process-control macros.

## Dependencies
This file is Linux-only and depends on `sanitizer_libc.h`, `sanitizer_platform_limits_posix.h`, and a host interceptor source that defines `COMMON_SYSCALL_PRE_READ_RANGE`, `COMMON_SYSCALL_PRE_WRITE_RANGE`, `COMMON_SYSCALL_POST_READ_RANGE`, `COMMON_SYSCALL_POST_WRITE_RANGE`, and the optional acquire/release, FD, fork, and blocking macros.

## Integration Points
Tool-specific syscall interceptors include this file and invoke the generated pre/post helpers around actual syscall execution. That lets ASan, MSan, TSan, and related runtimes share one ABI-knowledge source while still plugging in tool-specific memory semantics.

## Risks
The file is necessarily hand-maintained against a moving Linux ABI, so drift is the primary risk. Some hooks intentionally approximate kernel behavior until the post result is known, and the contract depends on tool-provided macros doing the right thing for memory and descriptor visibility. Because the table is broad rather than generated from kernel headers, omissions or stale structure sizes can surface as subtle false positives or false negatives.

## Test/Build Signals
The entire include is guarded by `#if SANITIZER_LINUX`, with many secondary platform exclusions such as Android-specific gaps. The stable exported naming pattern `__sanitizer_syscall_{pre,post}_impl_<name>` and successful compilation across all guarded syscall variants are the main build signals.
