# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_syscalls.inc

## Purpose
This Linux-only include file defines pre- and post-syscall memory-access annotations for sanitizer runtimes that intercept raw syscalls.

## Important APIs/data structures
It defines kernel-shaped structures such as `sanitizer_kernel_iovec`, `sanitizer_kernel_msghdr`, `sanitizer_kernel_mmsghdr`, `sanitizer_kernel_timespec`, `sanitizer_kernel_timeval`, `sanitizer_kernel_rusage`, `sanitizer_kernel_sockaddr`, and `sanitizer_kernel_open_how`. Helper functions `kernel_write_iovec` and `kernel_read_iovec` annotate vector payloads. The main surface is the large set of `PRE_SYSCALL(name)` and `POST_SYSCALL(name)` handlers.

## Control flow
For each syscall, the pre handler annotates user memory read by the kernel before the syscall, and the post handler annotates memory written by the kernel after successful return. Many no-memory-effect syscalls have empty handlers. Complex handlers cover vectors, message headers, signal sets, time structs, process status, filesystem metadata, socket addresses, and file-descriptor acquisition/release patterns.

## Dependencies
The file depends on `SANITIZER_LINUX`, `sanitizer_platform.h`, syscall interceptor macro definitions, sanitizer Linux type aliases, `COMMON_SYSCALL_PRE_READ_RANGE`, `COMMON_SYSCALL_POST_WRITE_RANGE`, and related fd/acquire/release macros supplied by the including runtime.

## Integration points
Linux sanitizer syscall interception code includes this file to generate hook bodies for syscall numbers or wrappers. It complements libc interceptors by handling direct syscall paths.

## Risks
The file is large and mirrors Linux kernel ABI details, so stale structure sizes or missing new syscalls can cause missed annotations. The read/write direction must match kernel semantics; mistakes lead to false positives or uninitialized-memory misses. Vector and message traversal must avoid trusting invalid user pointers too aggressively.

## Test/build signals
Signals include Linux sanitizer builds across architectures, syscall-interceptor tests for read/write, networking, signals, wait, timers, stat/statfs, mount, and iovec APIs, plus negative tests where failed syscalls should not mark output buffers as initialized.
