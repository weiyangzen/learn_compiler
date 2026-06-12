# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_netbsd.h

## Purpose
Defines the NetBSD-specific ABI mirror used by sanitizer interceptors. The file provides sanitizer-owned declarations for libc, networking, signal, ptrace, filesystem, ioctl, crypto, and CDB structures so the runtime can inspect user buffers without including unstable platform types at interceptor call sites.

## Important APIs/Data Structures
- `__sanitizer_get_link_map_by_dlopen_handle` and `GET_LINK_MAP_BY_DLOPEN_HANDLE` adapt NetBSD dynamic-loader handles to `link_map`.
- Size exports such as `struct_utsname_sz`, `struct_stat_sz`, `siginfo_t_sz`, `struct_kevent_sz`, `struct_FTS_sz`, `struct_regex_sz`, `struct_statvfs90_sz`, and many ioctl argument sizes provide runtime constants to interceptors.
- ABI mirror structs include `__sanitizer_aiocb`, `__sanitizer_sem_t`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_msghdr`, `__sanitizer_dirent`, `__sanitizer_sigaction`, ptrace descriptor/status structs, `__sanitizer_FILE`, `__sanitizer_ttyent`, `__sanitizer_cdbr`, and `__sanitizer_cdbw`.
- Constant declarations cover signal handlers, `SA_SIGINFO`, address families, ptrace requests, module-control operations, `glob`/`wordexp`, SysV shared-memory commands, `MAP_FIXED`, `SEGV_*` codes, hash context sizes, `unvis` return codes, and a very large NetBSD ioctl catalog.
- Layout-check macros `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET` are provided for companion implementation checks.

## Control Flow
This header has no runtime control flow. Its logic is preprocessor-gated by `SANITIZER_NETBSD`, architecture macros, and compatibility selections such as `SIGACTION_SYMNAME __sigaction14`. The sanitizer runtime consumes the declarations from implementation files and interceptors, while separate platform-limit implementation code must define the exported sizes/constants and validate mirrored layouts.

## Dependencies
- Includes only `sanitizer_internal_defs.h` and `sanitizer_platform.h`.
- Depends on sanitizer integer aliases such as `uptr`, `OFF_T`, `u8`, `u16`, `u32`, and `u64`.
- Assumes NetBSD system ABI details for signal sets, file structures, ptrace payloads, ioctl encoding fields, crypto digest APIs, and CDB reader/writer structs.

## Integration Points
This file is included by `sanitizer_posix.h` and by NetBSD-specific interceptor code through the platform limits layer. Ioctl interceptors use the request constants and argument-size declarations to decide how much user memory to validate. Signal handling and crash reporting use the sigaction/siginfo mirrors and `SIGACTION_SYMNAME`. Network, passwd/group, glob, wordexp, ptrace, and file interceptors use the mirrored structs to compute field offsets safely.

## Risks
- The file is an ABI contract; any NetBSD libc or kernel header drift can silently break interceptor memory validation if the companion checks are not updated.
- The ioctl surface is broad and easy to desynchronize because each request generally needs both a numeric constant and, when applicable, an argument-size declaration.
- Some definitions intentionally simplify generic code by setting unsupported shared-memory constants to `-1`; callers must treat those as sentinel values, not valid commands.
- Architecture-specific padding in `addrinfo`, signal, and NVMM declarations is fragile across non-mainstream NetBSD targets.

## Test/Build Signals
Useful signals are NetBSD compiler builds that instantiate the `CHECK_*` macros, sanitizer interceptor tests for ioctl, ptrace, signal, glob/wordexp, passwd/group, and socket APIs, plus link checks proving every declared exported size or constant is defined. Cross-architecture NetBSD builds are important because several layouts differ by target ABI.
