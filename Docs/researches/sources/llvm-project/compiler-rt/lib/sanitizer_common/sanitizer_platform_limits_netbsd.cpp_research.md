# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_netbsd.cpp

## Purpose
`sanitizer_platform_limits_netbsd.cpp` defines and validates NetBSD-specific ABI limits for sanitizer interceptors. It converts a very large NetBSD header surface into exported sanitizer size variables, constants, ptrace identifiers, ioctl request numbers, and helper functions, then checks sanitizer mirror types against native NetBSD layouts.

## Important APIs/data structures
The file defines `__sanitizer_get_link_map_by_dlopen_handle`, using `internal_dlinfo(handle, RTLD_DI_LINKMAP, &p)` to recover a native link-map pointer. It also defines helper functions and values such as `ucontext_t_sz`, `__sanitizer_in_addr_sz`, `sig_ign`, `sig_dfl`, `sig_err`, `sa_siginfo`, `__sanitizer_bufsiz`, `shmctl_ipc_stat`, `map_fixed`, `af_inet`, `af_inet6`, `glob_nomatch`, `glob_altdirfunc`, `wordexp_wrde_dooffs`, and `path_max`.

The exported size variables cover common POSIX structs, NetBSD-specific ptrace structs, filesystem and terminal structs, System V IPC, `kevent`, `timex`, `utmp`/`utmpx`, `FTS`, regex, and many device/ioctl payload structures. The file also exports ptrace request constants such as `ptrace_pt_io`, `ptrace_pt_lwpinfo`, `ptrace_pt_set_event_mask`, register access requests when present, and process I/O direction constants.

The ioctl surface is broad. It includes request values and payload sizes for networking, ALTQ, crypto, APM, device-mapper, DVB, storage, audio, USB, wscons, V4L2-style interfaces, RAID, iSCSI, IP filter, SMB, and x86_64 NVMM when available.

## Control flow
The entire file is gated by `#if SANITIZER_NETBSD`. Before including native headers it defines NetBSD feature macros such as `_KMEMUSER`, `RAY_DO_SIGLEV`, and `__LEGACY_PT_LWPINFO`. It then includes many NetBSD headers, with compatibility fallbacks for missing or changed interfaces. Examples include fallback definitions for older `PT_LWPSTATUS` and `PT_LWPNEXT`, optional iSCSI headers, optional IP filter headers, SMB ioctl structure definitions for newer NetBSD versions, filemon compatibility, and USB `urio` compatibility.

Runtime logic is limited to `__sanitizer_get_link_map_by_dlopen_handle`, `ucontext_t_sz`, and `__sanitizer_in_addr_sz`. Most of the file consists of exported variable initializers using `sizeof(native_type)` or native constant assignments. Conditional blocks set absent ptrace register structures and requests to `-1` when the native macros are unavailable, and x86_64-only code exports NVMM sizes.

At the end, compile-time checks compare sanitizer mirror types and member offsets for link-map iteration, glob, networking, I/O vectors, message headers, directory entries, polling, signals, wordexp, `FILE`, time, IPC, shared memory, interfaces, password/group records, and module-control structures. It also defines a NetBSD 9.0 `statvfs90` size compatibility value.

## Dependencies
The file depends on `sanitizer_platform.h`, many NetBSD system and device headers, then `sanitizer_internal_defs.h`, `sanitizer_libc.h`, and `sanitizer_platform_limits_netbsd.h` after native headers to avoid conflicts. Native dependencies span core `sys/*` headers, networking headers, device-specific ioctl headers, crypto headers, USB/wscons/audio/storage headers, libc headers such as `dirent.h`, `dlfcn.h`, `glob.h`, `pthread.h`, `pwd.h`, `regex.h`, `semaphore.h`, `signal.h`, `stdio.h`, `time.h`, `vis.h`, and `wordexp.h`, plus optional x86_64 NVMM headers.

## Integration points
This file is the definition and validation side for NetBSD platform-limits declarations used by sanitizer interceptors. NetBSD interceptors rely on its exported constants to understand ptrace requests, ioctl payloads, socket and filesystem metadata, `FILE` internals, signal structures, directory entries, IPC structures, and device-specific APIs.

It also integrates with `sanitizer_platform_interceptors.h`, whose NetBSD `SANITIZER_INTERCEPT_*` decisions require the ABI information defined here and in the paired NetBSD limits header.

## Risks
The largest risk is NetBSD header and version drift. This file tracks a wide set of kernel, libc, and device APIs, many of which are optional or version-sensitive. Compatibility fallbacks reduce build breakage but can become stale if native structures or ioctl encodings change.

The include surface is also risky. Because many headers define overlapping macros and legacy aliases, include order matters; sanitizer headers are intentionally included after native headers. The file uses `-1` sentinels for absent ptrace capabilities, so consumers must not assume every exported value is a valid request or size. Device-specific ioctl lists are especially maintenance-heavy because they are broad and not always present in minimal NetBSD configurations.

## Test/build signals
Successful NetBSD builds are a strong signal because this file performs many compile-time size and offset checks, including `dl_phdr_info`, `glob_t`, `addrinfo`, `hostent`, `iovec`, `msghdr`, `cmsghdr`, `dirent`, `ifconf`, `pollfd`, `sigset_t`, `sigaction`, `wordexp_t`, `FILE`, `tm`, `ipc_perm`, `shmid_ds`, `ifaddrs`, `timeb`, `passwd`, `group`, and `modctl_load_t`. Runtime signals come from NetBSD sanitizer tests that exercise ptrace, signals, directory and filesystem calls, networking, glob/wordexp, `FILE` interception, SysV IPC, module control, and ioctl-heavy device APIs.
