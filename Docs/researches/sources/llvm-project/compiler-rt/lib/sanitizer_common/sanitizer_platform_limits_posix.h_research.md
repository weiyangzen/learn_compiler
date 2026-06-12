# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_posix.h

## Purpose
Declares the sanitizer-side POSIX ABI model for Linux, Apple, Haiku, and AIX. Interceptors include this header to know platform structure sizes, field layouts, constants, and ioctl encoding rules without depending directly on all target system headers.

## Important APIs/Data Structures
- Size exports cover core libc and kernel structs such as `stat`, `stat64`, `rusage`, `siginfo_t`, `pthread_*`, `timespec`, `statfs`, `regex_t`, Linux kernel `stat`, `epoll_event`, `sysinfo`, `cap_user_*`, SysV IPC, ptrace register sets, and ioctl payloads.
- Mirror structs include `__sanitizer_iocb`, `__sanitizer_io_event`, `__sanitizer___sysctl_args`, `__sanitizer_sem_t`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_XDR`, account/group/time/socket/directory/signal/network/glob/wordexp/file/obstack/cookie-IO types, and `__sanitizer_perf_event_attr`.
- Signal declarations define `__sanitizer_sigset_t`, `__sanitizer_siginfo`, `__sanitizer_sigaction`, kernel sigaction/set mirrors, handler pointer aliases, and exported `sig_ign`, `sig_dfl`, `sig_err`, and `sa_siginfo`.
- Ioctl support defines `IOC_*` bit widths, masks, shifts, decoding macros, event limits, structure-size exports, `IOCTL_NOT_PRESENT`, and many request-number exports.
- Helpers include `ucontext_t_sz(void *uctx)`, `__sanitizer_in_addr_sz(int af)`, and `ptrace_data_arg`.

## Control Flow
The header is entirely declarative except for the inline `ptrace_data_arg` template, which compensates for Linux/sparc ptrace argument reversal for selected register requests. Most behavior is selected by preprocessor branches for operating system, libc, architecture, word size, Android, Apple, Haiku, AIX, musl, and glibc version constraints.

## Dependencies
- Includes `sanitizer_internal_defs.h`, `sanitizer_mallinfo.h`, and `sanitizer_platform.h`; sparc may include `sanitizer_glibc_version.h`.
- Depends on sanitizer fixed-width aliases, `SANITIZER_*` platform macros, and companion `.cpp` definitions for exported constants.
- Its layout-check macros require standard `sizeof` and `offsetof` compatibility with real system types in implementation files.

## Integration Points
This is the primary ABI contract consumed by POSIX sanitizer interceptors. `sanitizer_posix.h` includes it, and `sanitizer_platform_limits_posix.cpp` defines and validates it. Interceptors for libc calls such as `recvmsg`, `getaddrinfo`, `sigaction`, `ioctl`, `ptrace`, `glob`, `wordexp`, `getpwnam`, `getgrnam`, and file/stat APIs depend on the mirror structs and exported constants to validate memory and copy fields correctly.

## Risks
- Manual structure mirrors are fragile across libc versions, architecture ABIs, and feature-test macros.
- Some definitions intentionally track non-POSIX libc behavior, such as glibc `msghdr` field types, so “simplifying” to the standard layout can break real targets.
- Ioctl decoding constants are architecture-sensitive, especially powerpc, mips, sparc, and Linux event constants.
- The header supports many target combinations; an apparently local change can break an untested platform branch.

## Test/Build Signals
Builds should compile `sanitizer_platform_limits_posix.cpp` on each supported platform so `CHECK_*` macros validate size and offset compatibility. Interceptor tests for sockets, signals, ioctl, ptrace, stat/statfs, glob/wordexp, XDR, SysV IPC, and directory APIs provide runtime coverage. Matrix coverage across glibc, musl, Android, Apple, Haiku, AIX, and multiple architectures is the main confidence signal.
