# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_posix.h

## Purpose
Declares low-level POSIX interfaces used by sanitizer runtimes. The header exposes internal syscall/libc wrappers and POSIX helper APIs while intentionally avoiding broader sanitizer runtime includes beyond platform-limit headers.

## Important APIs/Data Structures
- I/O wrappers: `internal_open`, `internal_close_range`, `internal_close`, `internal_read`, and `internal_write`.
- Memory wrappers: `internal_mmap`, `internal_munmap`, Linux `internal_mremap`, `internal_mprotect`, and `internal_madvise`.
- OS wrappers: `internal_filesize`, `internal_stat`, `internal_lstat`, `internal_fstat`, `internal_dup`, `internal_dup2`, `internal_readlink`, `internal_unlink`, `internal_rename`, `internal_lseek`, `internal_ptrace`, `internal_waitpid`, `internal_fork`, `internal_spawn`, `internal_sysctl`, `internal_sysctlbyname`, and `internal_execve`.
- Pthread/signal wrappers: weak `internal_pthread_create`, weak `internal_pthread_join`, `DEFINE_INTERNAL_PTHREAD_FUNCTIONS`, `internal_pthread_attr_getstack`, `internal_sigaction`, `internal_sigfillset`, `internal_sigemptyset`, and `internal_sigismember`.
- Utility declarations: `IsStateDetached`, `ReserveStandardFds`, `ShouldMockFailureToOpen`, `OpenReadsVaArgs`, `MmapNamed`, `GetNamedMappingFd`, `DecorateMapping`, and `__sanitizer_dirsiz`.

## Control Flow
This header has no runtime control flow except the `DEFINE_INTERNAL_PTHREAD_FUNCTIONS` macro, which emits direct calls to real pthread functions in runtimes that instantiate it. Preprocessor branches select NetBSD's `internal_ptrace` signature, Linux `mremap`, and platform-specific directory-entry sizing.

## Dependencies
- Includes `sanitizer_internal_defs.h` plus FreeBSD, NetBSD, generic POSIX, and Solaris platform-limit headers.
- Depends on `SANITIZER_POSIX`, `SANITIZER_LINUX`, `SANITIZER_NETBSD`, and `SANITIZER_FREEBSD` platform macros.
- Uses core sanitizer aliases such as `uptr`, `u32`, `u64`, `fd_t`, `OFF_T`, and `pid_t`.

## Integration Points
Most POSIX sanitizer implementation files include this header to access interceptor-bypassing wrappers. The mapping helpers in `sanitizer_posix.cpp`, libc-dependent helpers in `sanitizer_posix_libcdep.cpp`, and many tool-specific runtimes depend on these declarations. Signal code relies on `internal_sigaction` being implemented by each sanitizer so it can bypass interceptors.

## Risks
- The header warns that it should not include other sanitizer runtime headers; adding dependencies here can create include cycles or unwanted platform-header interactions.
- Weak pthread wrappers may be absent in some tools, so callers must respect availability assumptions.
- `internal_*` functions often return raw syscall-style error encodings, so callers must consistently use `internal_iserror`.
- Platform signature differences, especially NetBSD `ptrace`, can cause subtle ABI errors if generic code assumes one prototype.

## Test/Build Signals
Builds should verify this header remains lightweight and compiles under all `SANITIZER_POSIX` targets. Runtime signals include direct-wrapper tests for open/read/write/mmap/stat/dup/ptrace/wait/fork/exec, signal-installation tests proving interceptor bypass, and tool builds that instantiate `DEFINE_INTERNAL_PTHREAD_FUNCTIONS`.
