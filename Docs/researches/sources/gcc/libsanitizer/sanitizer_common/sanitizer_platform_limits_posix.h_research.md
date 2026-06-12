# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.h

## Purpose
This header defines the sanitizer-owned POSIX ABI mirror for Linux, Apple, and Haiku. It exposes extern declarations for platform sizes and constants, plus hand-written replacement structs and typedefs that sanitizer code can use without depending on libc layout details directly.

## Important APIs/Data Structures
- Exported size and constant declarations include `struct_stat_sz`, `struct_stat64_sz`, `struct_epoll_event_sz`, `struct_statvfs64_sz`, `struct_sockaddr_sz`, `struct_user_regs_struct_sz`, `struct_sock_fprog_sz`, `glob_nomatch`, `wordexp_wrde_dooffs`, `map_fixed`, and a large family of `IOCTL_*` request identifiers.
- Arch-dependent fixed constants such as `struct_kernel_stat_sz`, `struct_kernel_stat64_sz`, `struct___old_kernel_stat_sz`, and `struct_kexec_segment_sz` encode kernel ABI expectations at compile time.
- Major mirrored data structures include:
  - Async I/O and IPC: `__sanitizer_iocb`, `__sanitizer_io_event`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_sem_t`.
  - Networking and process interfaces: `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_msghdr`, `__sanitizer_cmsghdr`, `__sanitizer_mmsghdr`, `__sanitizer_addrinfo`, `__sanitizer_hostent`, `__sanitizer_pollfd`.
  - User and time structures: `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_timespec`, `__sanitizer_itimerspec`, `__sanitizer_timeval`, `__sanitizer_tm`, `__sanitizer_timeb`.
  - Signals and low-level kernel ABI: `__sanitizer_siginfo`, `__sanitizer_sigaction`, `__sanitizer_kernel_sigaction_t`, `__sanitizer_sigset_t`, `__sanitizer___sysctl_args`.
  - libc internals: `__sanitizer_FILE`, `_obstack` mirrors, `__sanitizer_cookie_io_functions_t`.
- Helper declarations `ucontext_t_sz(void *)`, `__user_cap_data_struct_sz(void *)`, and `__sanitizer_in_addr_sz(int)` cover cases where size is versioned or family-dependent.

## Control Flow
This file is declarative. Its effective behavior is driven by preprocessing:
1. It activates only for `SANITIZER_LINUX || SANITIZER_APPLE || SANITIZER_HAIKU`.
2. Feature macros establish whether `stat64` and `statfs64` support exist.
3. OS-, libc-, word-size-, and architecture-specific branches choose the correct mirrored layout for structs such as `dirent`, `sigaction`, `ipc_perm`, `FILE`, and message headers.
4. The header exposes only declarations; the companion `.cpp` computes actual values and validates layouts.

## Dependencies
- Includes `sanitizer_internal_defs.h`, `sanitizer_mallinfo.h`, and `sanitizer_platform.h`.
- Optionally includes `sanitizer_glibc_version.h` on sparc.
- Depends on platform feature macros and sanitizer portability macros such as `FIRST_32_SECOND_64`, `SANITIZER_WORDSIZE`, and libc selection macros.

## Integration Points
- Included by [sanitizer_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.h) to make the ABI mirror available to generic POSIX runtime code.
- Defines the types used by interceptors and syscall wrappers that need stable layouts independent of user translation-unit macros.
- Serves as the contract that [sanitizer_platform_limits_posix.cpp](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cpp) must satisfy with real `sizeof` results and compile-time offset checks.

## Risks
- Manual layout replication across many operating systems and architectures is fragile and expensive to keep current.
- The header mixes truly portable POSIX concepts with Linux-specific kernel ABI details and ioctl catalogs, which makes it broad and easy to regress.
- Multiple variants of `sigaction`, `siginfo`, `dirent`, and `FILE` mean consumers must respect the exact active platform branch.
- Some size information is hard-coded rather than derived dynamically, especially kernel stat sizes, so new architectures or ABI revisions need explicit maintenance.

## Test/Build Signals
- The header is designed to be validated by compile-time checks in the companion `.cpp`; build failures are the intended drift detector.
- Architecture-specific sanitizer builds are the main coverage mechanism because different branches only compile on specific targets.
- Any runtime tests that cross libc boundaries with mirrored structs indirectly depend on this header remaining accurate.
