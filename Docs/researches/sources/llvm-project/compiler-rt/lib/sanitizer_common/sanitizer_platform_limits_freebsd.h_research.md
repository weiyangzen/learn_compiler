# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_freebsd.h

## Purpose
`sanitizer_platform_limits_freebsd.h` declares sanitizer-owned mirrors of FreeBSD ABI types and constants. It gives interceptor code a stable internal vocabulary for FreeBSD structs, sizes, ioctl metadata, signal constants, filesystem metadata, socket types, and process-control interfaces while keeping most native system headers out of generic sanitizer sources.

## Important APIs/data structures
The header declares `__sanitizer_get_link_map_by_dlopen_handle` and maps `GET_LINK_MAP_BY_DLOPEN_HANDLE(handle)` to that helper. It declares exported size variables such as `struct_utsname_sz`, `struct_stat_sz`, `struct_rusage_sz`, `siginfo_t_sz`, `pthread_t_sz`, `timeval_sz`, `struct_statfs_sz`, `struct_statvfs_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, `struct_cap_rights_sz`, and `struct_cpuset_sz`.

Important mirror types include `__sanitizer_iocb`, `__sanitizer_io_event`, `__sanitizer___sysctl_args`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_timeval`, `__sanitizer_itimerval`, `__sanitizer_tm`, `__sanitizer_msghdr`, `__sanitizer_cmsghdr`, `__sanitizer_dirent`, `__sanitizer_sigset_t`, `__sanitizer_siginfo`, `__sanitizer_sigaction`, `__sanitizer_dl_phdr_info`, `__sanitizer_addrinfo`, `__sanitizer_hostent`, `__sanitizer_glob_t`, `__sanitizer_wordexp_t`, procctl reaper structs, `__sanitizer_cap_rights_t`, and `__sanitizer_cpuset_t`.

The header also declares `__sanitizer_dirsiz`, `__sanitizer_in_addr_sz`, signal constants, network family constants, `path_max`, `map_fixed`, `glob_*` constants, `wordexp_wrde_dooffs`, `__sanitizer_bufsiz`, and a large set of FreeBSD `IOCTL_*` request identifiers.

## Control flow
The file is declarative and entirely gated by `#if SANITIZER_FREEBSD`. It includes `<sys/_types.h>` so `__sanitizer_dirent` can follow the platform's `__INO64` setting. Preprocessor branches select ABI details such as `__sanitizer_time_t` width on i386, old uid/gid widths on selected architectures, ioctl bit-field layout on PowerPC and MIPS, and cpuset size based on `__FreeBSD_version`.

No runtime logic is implemented in the header. Consumers use the declared mirror structs and extern constants, while the paired `.cpp` supplies definitions and compile-time checks.

## Dependencies
The header depends on `sanitizer_internal_defs.h`, `sanitizer_platform.h`, and `sanitizer_platform_limits_posix.h`. It also depends on `<sys/_types.h>` for FreeBSD inode-layout selection. Definitions for the declared extern variables and helpers come from `sanitizer_platform_limits_freebsd.cpp`.

## Integration points
`sanitizer_platform_interceptors.h` includes this file on POSIX builds, and FreeBSD interceptor implementations use its mirror structs and constants when validating intercepted API arguments. The header integrates with the generic POSIX platform-limits layer by reusing shared definitions and by providing FreeBSD-specific overrides, absent-interface sentinels, ioctl encoders, and `SIGACTION_SYMNAME`.

## Risks
The primary risk is mirror-layout drift. If a struct field width, offset, or conditional architecture rule differs from the native FreeBSD ABI, interceptors may read or write the wrong memory. The directory entry layout, signal structures, cpuset sizing, procctl definitions, and ioctl bit encoding are especially sensitive.

The second risk is declaration/definition mismatch with the `.cpp`. Adding an extern here without defining it, or changing a mirror type without updating compile-time checks, will either break the build or weaken ABI validation.

## Test/build signals
The paired `.cpp` provides the main build signals through `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and offset checks against native FreeBSD types. Successful FreeBSD builds validate that declared mirror types are at least layout-compatible for the checked structures. Runtime signals come from FreeBSD sanitizer tests covering signals, sockets, directory iteration, sysctl, glob, wordexp, procctl, Capsicum, filesystem metadata, and ioctl interceptors.
