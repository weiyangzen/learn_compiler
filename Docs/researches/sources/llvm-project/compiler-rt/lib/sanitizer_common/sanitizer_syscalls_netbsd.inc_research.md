# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscalls_netbsd.inc

## Purpose
Provides generated NetBSD syscall pre/post hooks for sanitizer tools. The hooks annotate memory ranges, file descriptor synchronization, and fork events around libc/syscall boundaries so tools such as ASan, TSan, and MSan can model kernel reads and writes.

## Important APIs and Data Structures
The file defines `PRE_SYSCALL(name)` and `POST_SYSCALL(name)` functions named `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*`. It maps `PRE_READ`, `PRE_WRITE`, `POST_READ`, and `POST_WRITE` to tool-provided `COMMON_SYSCALL_*` macros and supplies default no-op definitions for acquire/release, fd, and fork hooks. It uses NetBSD platform structs and size constants from sanitizer platform limit headers via the including context.

## Control Flow
For each NetBSD syscall, the prehook marks user buffers the kernel will read or write before the call, and the posthook marks buffers actually initialized or read after success. Examples include `read` pre-writing the destination buffer and post-writing only `res` bytes, `write` pre-reading the source buffer, path syscalls reading NUL-terminated strings, socket syscalls handling sockaddr lengths, and `fork` forwarding to common fork hooks. The file contains 449 prehooks and 449 posthooks, with many generated TODO bodies for complex or compatibility syscalls.

## Dependencies
Compiled only under `SANITIZER_NETBSD`, it includes `sanitizer_platform.h` and `sanitizer_libc.h`. It depends heavily on macros supplied by the including sanitizer interceptor file and on generated NetBSD syscall metadata from `syscalls.master`.

## Integration Points
Tool-specific NetBSD interceptor implementations include this file after defining the `COMMON_SYSCALL_*` macros appropriate for their shadow memory or happens-before model. The exported pre/post functions are called by syscall interceptors around real kernel/libc calls.

## Risks
The file is generated and explicitly marked do-not-edit, so manual fixes may be overwritten. There are 298 TODO markers, meaning coverage is incomplete for some compatibility and complex syscalls. A few pointer annotations are easy to get wrong because prehook sizes can be larger than actual posthook writes. Generated path handling and struct sizes must match the NetBSD version used to build the sanitizer.

## Test and Build Signals
NetBSD sanitizer builds validate macro availability and struct size declarations. Runtime tests should cover representative read/write, path, socket, fd-close, fork, and compatibility syscall paths for ASan/MSan/TSan. Generated coverage should be refreshed when NetBSD `syscalls.master` changes.
