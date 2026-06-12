# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/syscall_wrappers/sendto.h

## Purpose
This header provides the Linux `linux_syscalls::sendto` wrapper that sends bytes to an optional socket destination address. It keeps the low-level syscall invocation behind an inline ErrorOr-returning API so libc internals can avoid duplicating errno conversion at call sites.

## Important APIs/Data Structures
Important API is `LIBC_INLINE ErrorOr<ssize_t> sendto(int sockfd, const void *buf, size_t len, int flags, const struct sockaddr *dest_addr, socklen_t addrlen)`. It invokes or selects among syscall numbers: `SYS_sendto`. Parameter and return data structures come from "hdr/types/socklen_t.h", "hdr/types/ssize_t.h", "hdr/types/struct_sockaddr.h", "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", ....

## Control Flow
Control flow calls `syscall_checked`, which converts Linux negative errno return ranges into `Error` and casts successful values; uses preprocessor selection for syscall availability or architecture-specific fallbacks.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/types/socklen_t.h", "hdr/types/ssize_t.h", "hdr/types/struct_sockaddr.h"; libc support headers "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h"; system/compiler headers <sys/syscall.h> // For syscall numbers.

## Integration Points
Integration point is the `LIBC_NAMESPACE_DECL::linux_syscalls` namespace. Higher-level libc entrypoints include this header instead of calling `<sys/syscall.h>` directly, while `syscall_wrappers/CMakeLists.txt` exposes it as a header-library target.

## Risks
Risks: kernel ABI availability differs by architecture, so the `#ifdef SYS_*` branches must match the target headers; socket pointer and length arguments are passed directly to the kernel, so caller-owned storage and socklen_t sizes must be correct.

## Test/Build Signals
Build signal is header-only compilation for Linux targets plus runtime syscall behavior in the libc entrypoints that consume this wrapper. The wrapper returns ErrorOr, so callers can test both success values and propagated errno codes.
