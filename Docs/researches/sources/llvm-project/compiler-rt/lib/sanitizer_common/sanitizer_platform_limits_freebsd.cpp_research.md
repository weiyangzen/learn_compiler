# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_freebsd.cpp

## Purpose
`sanitizer_platform_limits_freebsd.cpp` defines and validates the FreeBSD ABI constants declared by `sanitizer_platform_limits_freebsd.h`. It turns native FreeBSD headers into sanitizer-owned size variables, signal and socket constants, ioctl request numbers, and helper functions used by interceptors without requiring every interceptor source to include the full native header set.

## Important APIs/data structures
The file defines `__sanitizer_get_link_map_by_dlopen_handle`, which calls `internal_dlinfo(handle, RTLD_DI_LINKMAP, &p)` and returns the native `link_map` pointer or `nullptr`.

It exports many `unsigned` size variables in namespace `__sanitizer`, including core POSIX and FreeBSD ABI sizes such as `struct_utsname_sz`, `struct_stat_sz`, `struct_rusage_sz`, `siginfo_t_sz`, `struct_sigaction_sz`, `struct_stack_t_sz`, `pthread_t_sz`, `pthread_mutex_t_sz`, `struct_sched_param_sz`, `struct_statfs_sz`, `struct_sockaddr_sz`, `struct_statvfs_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, `struct_StringList_sz`, `struct_cap_rights_sz`, and `struct_cpuset_sz`.

It also exports constants and helpers: `sig_ign`, `sig_dfl`, `sig_err`, `sa_siginfo`, `shmctl_ipc_stat`, `map_fixed`, `af_inet`, `af_inet6`, `__sanitizer_in_addr_sz`, `__sanitizer_dirsiz`, `glob_nomatch`, `glob_altdirfunc`, `wordexp_wrde_dooffs`, `path_max`, `__sanitizer_bufsiz`, many `IOCTL_*` request values, `si_SEGV_MAPERR`, `si_SEGV_ACCERR`, `unvis_valid`, and `unvis_validpush`.

## Control flow
The entire file is compiled only under `#if SANITIZER_FREEBSD`. It includes the FreeBSD system headers needed to expose native structs, constants, and ioctl request macros, then includes sanitizer headers after system headers to avoid name clashes.

Runtime logic is limited. `__sanitizer_get_link_map_by_dlopen_handle` performs one `internal_dlinfo` call, `ucontext_t_sz` returns `sizeof(ucontext_t)`, `__sanitizer_in_addr_sz` switches between IPv4 and IPv6 address sizes, and `__sanitizer_dirsiz` calls `_GENERIC_DIRSIZ` because FreeBSD directory record length can differ for cases such as NFS. Most of the file is static initialization of exported size and constant variables.

After the namespace definitions, the file uses `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET` to verify that sanitizer mirror types match native FreeBSD types and member offsets.

## Dependencies
The file depends on `sanitizer_platform.h` for the FreeBSD gate, a broad set of FreeBSD system headers for native ABI declarations, and sanitizer headers `sanitizer_internal_defs.h`, `sanitizer_libc.h`, and `sanitizer_platform_limits_freebsd.h`. Important native dependencies include headers for Capsicum, cpuset, mount/stat/statvfs, mqueue, SysV IPC, sockets, networking, `dirent`, `dlfcn`, `fts`, glob, passwd/group, regex, semaphores, signals, termios, tty entries, vis, wordexp, and sound/ioctl interfaces.

## Integration points
This file is the definition side of `sanitizer_platform_limits_freebsd.h`. FreeBSD interceptors use its exported variables to size user buffers, interpret structs passed to libc or syscalls, identify ioctl payload sizes, and compare signal/socket/filesystem constants. `GET_LINK_MAP_BY_DLOPEN_HANDLE` in the header resolves to the `__sanitizer_get_link_map_by_dlopen_handle` implementation here.

It also integrates with the build as an ABI conformance test: the compile-time checks fail when a sanitizer mirror type no longer matches the native FreeBSD layout.

## Risks
The main risk is ABI drift in FreeBSD headers. A struct size, member offset, ioctl value, or constant can change across FreeBSD versions or architectures, breaking build-time checks or causing interceptors to mis-handle native buffers. The file has version-sensitive areas such as `SOUND_VERSION`, `cap_rights_t`, `cpuset_t`, procctl reaper structs, and directory entry sizing.

Another risk is header interaction. This file includes many native headers and explicitly orders sanitizer headers after them to avoid clashes. Adding new includes or moving sanitizer includes earlier can introduce macro and type conflicts.

## Test/build signals
Successful FreeBSD compilation is a strong signal because the file contains extensive compile-time ABI checks for `dl_phdr_info`, `glob_t`, `addrinfo`, `hostent`, `iovec`, `msghdr`, `cmsghdr`, `dirent`, `ifconf`, `pollfd`, `sigaction`, `siginfo_t`, `wordexp_t`, `tm`, `ipc_perm`, `shmid_ds`, `ifaddrs`, `timeb`, `passwd`, `group`, optional XDR types, `sem_t`, `cap_rights_t`, and `cpuset_t`. Runtime sanitizer tests that exercise FreeBSD interceptors for sockets, directories, signals, IPC, glob, wordexp, Capsicum, procctl, and ioctl handling provide behavioral validation.
