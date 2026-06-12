# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_freebsd.h

## Purpose
`sanitizer_platform_limits_freebsd.h` declares libsanitizer’s FreeBSD ABI mirror. It provides sanitizer-owned structure definitions, size variables, constant declarations, and helper APIs that let interceptors describe FreeBSD user/kernel interfaces in a stable internal vocabulary instead of depending directly on native system headers at every call site.

## Important APIs/data structures
The header exposes `__sanitizer_get_link_map_by_dlopen_handle` plus `GET_LINK_MAP_BY_DLOPEN_HANDLE(handle)` for recovering a `link_map` from a dlopen handle. It declares many exported size and constant variables that are defined in the corresponding `.cpp`, such as `struct_stat_sz`, `struct_sched_param_sz`, `struct_procctl_reaper_status_sz`, `IOCTL_*`, `sig_ign`, `af_inet`, and `path_max`.

The core data structures are sanitizer mirror types that intentionally match FreeBSD ABI layouts: `__sanitizer_iocb`, `__sanitizer_io_event`, `__sanitizer___sysctl_args`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_timeval`, `__sanitizer_tm`, `__sanitizer_msghdr`, `__sanitizer_cmsghdr`, `__sanitizer_dirent`, `__sanitizer_sigset_t`, `__sanitizer_siginfo`, `__sanitizer_sigaction`, `__sanitizer_dl_phdr_info`, `__sanitizer_addrinfo`, `__sanitizer_hostent`, `__sanitizer_glob_t`, `__sanitizer_wordexp_t`, and FreeBSD-specific procctl, Capsicum, and cpuset wrappers. The helper declarations `u16 __sanitizer_dirsiz(const __sanitizer_dirent *dp)` and `uptr __sanitizer_in_addr_sz(int af)` expose layout-sensitive logic that cannot be represented as a simple macro.

## Control flow
Like the Linux and NetBSD platform-limits headers, this file is mostly declarative. It is entirely gated behind `#if SANITIZER_FREEBSD`, ensuring the types only participate in FreeBSD builds. The preprocessor uses a few target-specific branches, such as picking `struct___old_kernel_stat_sz` based on `__powerpc64__` and choosing `__sanitizer_time_t` width differently on `__i386__`. It also includes `<sys/_types.h>` early so the `__sanitizer_dirent` definition can follow the platform’s `__INO64` choice for inode fields.

At runtime, downstream code treats these declarations as a schema: external constants are read from the paired `.cpp`, and mirror structs are used for cross-boundary marshalling or offset checks. The header itself contains no executable logic beyond the helper prototypes and macro alias for `GET_LINK_MAP_BY_DLOPEN_HANDLE`.

## Dependencies
The file depends on `sanitizer_internal_defs.h`, `sanitizer_platform.h`, and `sanitizer_platform_limits_posix.h` for basic integer types, platform gating, and shared POSIX mirror definitions. It also pulls in `<sys/_types.h>` specifically to choose the correct `dirent` layout variant. Many identifiers declared here correspond to system headers included only in the `.cpp`, keeping header exposure smaller than implementation exposure.

## Integration points
This header is included by `sanitizer_platform_interceptors.h` on POSIX/FreeBSD builds and by implementation files that need FreeBSD-specific layout knowledge. Its declarations are paired directly with definitions and validation checks in `sanitizer_platform_limits_freebsd.cpp`. Interceptors for signals, sockets, filesystem metadata, sysctl, directory iteration, procctl, wordexp, XDR, and ioctl-heavy interfaces all rely on these mirror structures and constants to safely inspect user arguments and native buffers.

## Risks
The primary risk is ABI drift: if any mirror struct stops matching FreeBSD’s real layout, sanitizers may misread intercepted buffers or build-time checks will fail. Several definitions encode platform quirks, including 32-bit `time_t` selection on i386 and conditional inode layout in `__sanitizer_dirent`; these are easy places for silent divergence if FreeBSD changes its ABI contract. The breadth of declared `IOCTL_*` symbols also means the header becomes a maintenance hotspot whenever device interfaces evolve.

## Test/build signals
The header is designed to be validated by the compile-time checks in `sanitizer_platform_limits_freebsd.cpp`, which compare many of these mirror structures against native types and offsets. The presence of explicit fallback constants like `struct_shminfo_sz` and `struct_shm_info_sz` set to `-1` signals that some interfaces are intentionally absent and consumers must handle that. Successful FreeBSD compilation plus the downstream ABI assertions are the main build signals for this file.
