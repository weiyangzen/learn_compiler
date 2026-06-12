# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_netbsd.cpp

## Purpose
`sanitizer_netbsd.cpp` provides NetBSD-specific low-level sanitizer libc wrappers. It replaces many generic syscall paths with NetBSD libc-private syscall entry points or resolved real libc symbols so sanitizer runtime code can avoid intercepted wrappers and use NetBSD ABI names.

## Important APIs/Data Structures
- `GetRealLibcAddress`, `DEFINE__REAL`, and `_REAL` lazily resolve real libc functions through `dlsym(RTLD_NEXT)` or `RTLD_DEFAULT`.
- Memory wrappers include `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_madvise`, and an unimplemented `internal_mremap`.
- File/process wrappers include `internal_open`, `internal_close`, `internal_read`, `internal_write`, `internal_ftruncate`, stat/lstat/fstat via `__stat50` family, dup/dup2, readlink, unlink, rename, lseek, execve, waitpid, pid getters, and dlinfo.
- Thread/signal/time wrappers include `GetTid`, `TgKill`, `NanoTime`, `internal_clock_gettime`, `internal_sigaltstack`, `internal_sigprocmask`, `internal_sigfillset`, `internal_sigemptyset`, `internal_sigdelset`, and `internal_clone`.
- `internal_sysctl` and `internal_sysctlbyname` expose NetBSD sysctl access for shared platform code.

## Control Flow
Compilation is gated by `SANITIZER_NETBSD`. Each wrapper either calls a checked NetBSD private syscall symbol such as `_sys_open`, `_sys_read`, `_sys___nanosleep50`, or resolves the real libc function once and caches the function pointer. EINTR-sensitive read/write/ftruncate paths use `HANDLE_EINTR`. Unsupported APIs report and die (`internal_prctl`) or check-fail (`internal_mremap`); unsupported `close_range` returns `-1`.

## Dependencies
The file depends on NetBSD system headers, libc versioned symbols such as `__stat50`, private syscall entry points, dynamic loading through `dlsym`, `sanitizer_linux.h` declarations, `sanitizer_mutex.h`, placement new, proc maps, and sanitizer internal libc helpers.

## Integration Points
Shared code declared in `sanitizer_linux.h` and used by sanitizer_common links to these NetBSD definitions instead of the generic Linux implementations. Stack/process/address-space helpers in other files use `internal_sysctl`, stat wrappers, signal wrappers, and NetBSD thread IDs from this file.

## Risks
The implementation relies on NetBSD-specific private or versioned symbols being present. Lazy `dlsym` resolution can fail during unusual loader states, at which point the runtime aborts. Several APIs are intentionally unsupported, so shared callers must not assume Linux-equivalent `mremap`, `prctl`, or `close_range`. Function pointer casts through macros must match exact ABI signatures.

## Test/Build Signals
Build signals are NetBSD compiler-rt sanitizer_common builds and link checks for all referenced private symbols. Runtime tests should cover file/stat wrappers, signal mask operations, thread ID and thread kill, sysctl binary-name and ASLR/MPROTECT checks, clone use where supported, and graceful behavior for unsupported APIs that shared code may probe.
