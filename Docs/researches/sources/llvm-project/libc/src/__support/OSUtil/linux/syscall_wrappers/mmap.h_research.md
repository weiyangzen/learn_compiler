# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/syscall_wrappers/mmap.h

## Purpose
This header provides the Linux `linux_syscalls::mmap` wrapper that maps files or anonymous memory into the process address space. It keeps the low-level syscall invocation behind an inline ErrorOr-returning API so libc internals can avoid duplicating errno conversion at call sites.

## Important APIs/Data Structures
Important API is `LIBC_INLINE ErrorOr<void *> mmap(void *addr, size_t size, int prot, int flags, int fd, off_t offset)`. It invokes or selects among syscall numbers: `SYS_mmap`, `SYS_mmap2`. Parameter and return data structures come from "hdr/errno_macros.h", "hdr/types/off_t.h", "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h", ....

## Control Flow
Control flow calls `syscall_checked`, which converts Linux negative errno return ranges into `Error` and casts successful values; uses preprocessor selection for syscall availability or architecture-specific fallbacks; validates non-negative offsets, translates `SYS_mmap2` offsets into 4096-byte units, and rejects offsets that cannot fit in `long`.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/errno_macros.h", "hdr/types/off_t.h"; libc support headers "src/__support/OSUtil/linux/syscall.h" // For syscall_checked, "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h"; system/compiler headers <sys/syscall.h> // For syscall numbers.

## Integration Points
Integration point is the `LIBC_NAMESPACE_DECL::linux_syscalls` namespace. Higher-level libc entrypoints include this header instead of calling `<sys/syscall.h>` directly, while `syscall_wrappers/CMakeLists.txt` exposes it as a header-library target.

## Risks
Risks: kernel ABI availability differs by architecture, so the `#ifdef SYS_*` branches must match the target headers; offset width and sign conversion are architecture-sensitive.

## Test/Build Signals
Build signal is header-only compilation for Linux targets plus runtime syscall behavior in the libc entrypoints that consume this wrapper. The wrapper returns ErrorOr, so callers can test both success values and propagated errno codes.
