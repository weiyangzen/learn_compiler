# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.h

## Purpose
This header is the declaration surface for POSIX-specific low-level sanitizer runtime services. It defines the internal syscall/libc wrapper API, signal helpers, mapping decoration hooks, and a few portability macros used by the POSIX implementations.

## Important APIs/Data Structures
- Low-level file and descriptor wrappers: `internal_open`, `internal_close`, `internal_read`, `internal_write`, `internal_dup`, `internal_dup2`, `internal_lseek`, `internal_unlink`, `internal_rename`, `internal_readlink`.
- Memory wrappers: `internal_mmap`, `internal_munmap`, `internal_mremap`, `internal_mprotect`, `internal_madvise`.
- Process and system wrappers: `internal_stat`, `internal_lstat`, `internal_fstat`, `internal_waitpid`, `internal_fork`, `internal_spawn`, `internal_execve`, `internal_sysctl`, `internal_sysctlbyname`, `internal_ptrace`.
- Signal and pthread integration:
  - `internal_sigaction`, `internal_sigfillset`, `internal_sigemptyset`, `internal_sigismember`
  - weak `internal_pthread_create` and `internal_pthread_join`
  - `internal_pthread_attr_getstack`
  - `DEFINE_INTERNAL_PTHREAD_FUNCTIONS` macro for tool-specific bypass implementations.
- Mapping customization hooks:
  - `GetNamedMappingFd()`
  - `DecorateMapping()`
  - `MmapNamed()`
- Miscellaneous helpers: `ReserveStandardFds()`, `ShouldMockFailureToOpen()`, `OpenReadsVaArgs()`, `IsStateDetached()`, and `__sanitizer_dirsiz(dp)` on non-FreeBSD.

## Control Flow
This header is declarative. Its main structural logic is:
1. Include platform-limit headers so common POSIX code can rely on sanitizer-owned ABI mirrors for FreeBSD, NetBSD, generic POSIX, and Solaris.
2. Under `SANITIZER_POSIX`, declare the internal wrapper API that implementation files provide.
3. Use weak declarations and helper macros so each sanitizer frontend can bypass interceptors where necessary, especially for `pthread_create`, `pthread_join`, and `sigaction`.
4. Handle one real platform signature split: `internal_ptrace` uses a different fourth-argument type on NetBSD.

## Dependencies
- Includes `sanitizer_internal_defs.h` plus the platform-limits headers for FreeBSD, NetBSD, POSIX, and Solaris.
- Intentionally avoids broader sanitizer runtime includes so it can stay low-level and reusable.
- Uses sanitizer aliases such as `fd_t`, `OFF_T`, `uptr`, and `pid_t`.

## Integration Points
- Implemented primarily by [sanitizer_posix.cpp](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.cpp) and [sanitizer_posix_libcdep.cpp](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix_libcdep.cpp).
- Consumed by common runtime code that needs raw syscalls or libc calls without passing through intercepted versions.
- The platform-limits includes make this header the main choke point where generic POSIX code gains access to OS-specific ABI mirror types.

## Risks
- Because this API sits below interceptor layers, wrong declarations here can create recursion bugs or ABI mismatches that are difficult to diagnose.
- The weak pthread hooks mean behavior can vary by tool depending on whether a frontend supplies a strong override.
- The NetBSD-specific `internal_ptrace` signature split is easy to overlook when changing call sites.
- The header is intentionally broad and foundational, so churn here has wide downstream impact across sanitizer runtimes.

## Test/Build Signals
- Any POSIX sanitizer build must compile against this header, so signature mismatches are caught early.
- Runtime tests that spawn processes, manipulate mappings, install signal handlers, or create threads all depend on the contracts declared here.
- The `DEFINE_INTERNAL_PTHREAD_FUNCTIONS` macro suggests frontend-specific integration tests are important to ensure interceptor bypass behavior remains correct.
