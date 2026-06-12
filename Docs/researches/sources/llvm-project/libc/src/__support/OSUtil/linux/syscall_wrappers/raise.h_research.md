# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/syscall_wrappers/raise.h

## Purpose
This header provides the Linux `linux_syscalls::raise` wrapper that sends a signal to the calling thread through tgkill. It keeps the low-level syscall invocation behind an inline ErrorOr-returning API so libc internals can avoid duplicating errno conversion at call sites.

## Important APIs/Data Structures
Important API is `LIBC_INLINE ErrorOr<int> raise(int sig)`. It invokes or selects among syscall numbers: `SYS_getpid`, `SYS_gettid`, `SYS_tgkill`. Parameter and return data structures come from "hdr/signal_macros.h", "hdr/types/sigset_t.h", "src/__support/OSUtil/linux/syscall.h" // syscall_impl, "src/__support/OSUtil/linux/syscall_wrappers/rt_sigprocmask.h", "src/__support/common.h", "src/__support/error_or.h", ....

## Control Flow
Control flow calls `syscall_impl`, then performs wrapper-local checks where the raw kernel return needs custom handling; checks negative integer or pointer-like results and returns `Error(-ret)` style failures; uses preprocessor selection for syscall availability or architecture-specific fallbacks; temporarily blocks signals with an RAII guard, obtains pid/tid, calls `tgkill`, and restores the old mask.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/signal_macros.h", "hdr/types/sigset_t.h"; libc support headers "src/__support/OSUtil/linux/syscall.h" // syscall_impl, "src/__support/OSUtil/linux/syscall_wrappers/rt_sigprocmask.h", "src/__support/common.h", "src/__support/error_or.h", "src/__support/macros/config.h"; system/compiler headers <sys/syscall.h> // For syscall numbers.

## Integration Points
Integration point is the `LIBC_NAMESPACE_DECL::linux_syscalls` namespace. Higher-level libc entrypoints include this header instead of calling `<sys/syscall.h>` directly, while `syscall_wrappers/CMakeLists.txt` exposes it as a header-library target.

## Risks
Risks: kernel ABI availability differs by architecture, so the `#ifdef SYS_*` branches must match the target headers; manual negative-return conversion must not treat legitimate non-negative values as errors; signal-mask restoration in the guard destructor must preserve the original error if restore fails.

## Test/Build Signals
Build signal is header-only compilation for Linux targets plus runtime syscall behavior in the libc entrypoints that consume this wrapper. The wrapper returns ErrorOr, so callers can test both success values and propagated errno codes.
