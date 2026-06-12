# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/syscall_wrappers/socketpair.h

## Purpose
This header provides the Linux `linux_syscalls::socketpair` wrapper that creates a connected pair of sockets. It keeps the low-level syscall invocation behind an inline ErrorOr-returning API so libc internals can avoid duplicating errno conversion at call sites.

## Important APIs/Data Structures
Important API is `LIBC_INLINE ErrorOr<int> socketpair(int domain, int type, int protocol, int sv[2])`. It invokes or selects among syscall numbers: `SYS_socketpair`. Parameter and return data structures come from "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h", <sys/syscall.h> // For syscall numbers.

## Control Flow
Control flow calls `syscall_checked`, which converts Linux negative errno return ranges into `Error` and casts successful values; uses preprocessor selection for syscall availability or architecture-specific fallbacks.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h"; system/compiler headers <sys/syscall.h> // For syscall numbers.

## Integration Points
Integration point is the `LIBC_NAMESPACE_DECL::linux_syscalls` namespace. Higher-level libc entrypoints include this header instead of calling `<sys/syscall.h>` directly, while `syscall_wrappers/CMakeLists.txt` exposes it as a header-library target.

## Risks
Risks: kernel ABI availability differs by architecture, so the `#ifdef SYS_*` branches must match the target headers; socket pointer and length arguments are passed directly to the kernel, so caller-owned storage and socklen_t sizes must be correct.

## Test/Build Signals
Build signal is header-only compilation for Linux targets plus runtime syscall behavior in the libc entrypoints that consume this wrapper. The wrapper returns ErrorOr, so callers can test both success values and propagated errno codes.
