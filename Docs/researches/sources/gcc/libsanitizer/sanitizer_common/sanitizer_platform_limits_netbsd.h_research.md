# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_netbsd.h

## Purpose
This header is the NetBSD-specific ABI description layer for sanitizer runtimes. It declares the sizes, constants, and shadow structure layouts that sanitizer interceptors use instead of depending directly on libc or kernel headers at every call site.

## Important APIs/Data Structures
- `__sanitizer_get_link_map_by_dlopen_handle()` and `GET_LINK_MAP_BY_DLOPEN_HANDLE(handle)` expose NetBSD-specific `dlopen` handle to `link_map` conversion.
- Size declarations such as `struct_utsname_sz`, `struct_stat_sz`, `siginfo_t_sz`, `struct_kevent_sz`, `struct_FTS_sz`, `struct_statvfs_sz`, and many others provide runtime-visible ABI facts.
- `ucontext_t_sz(void *ctx)` is declared as a helper because context size may depend on the actual captured machine state.
- Core mirror types include `__sanitizer_sigevent`, `__sanitizer_aiocb`, `__sanitizer_sem_t`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_ifaddrs`, `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_tm`, `__sanitizer_msghdr`, `__sanitizer_sigaction`, `__sanitizer_dl_phdr_info`, `__sanitizer_glob_t`, `__sanitizer_wordexp_t`, `__sanitizer_FILE`, and ptrace-related structs.
- The header also publishes NetBSD-specific control constants such as `modctl_*`, `ptrace_pt_*`, `shmctl_ipc_stat`, signal sentinel values, `IOC_*` ioctl bitfield macros, and a very large catalog of `IOCTL_*` request identifiers.
- Validation helper macros `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET` define the compile-time contract expected by a companion implementation unit.

## Control Flow
This file has no executable control flow. Its logic is entirely declarative and preprocessor-driven:
1. It activates only under `SANITIZER_NETBSD`.
2. It declares exported globals and manual struct mirrors grouped by subsystem: process, time, signals, networking, IPC, ptrace, stdio, and ioctl payloads.
3. It defines ioctl decoding macros and validation macros that other translation units use to populate and verify these declarations against real system headers.

## Dependencies
- Includes only `sanitizer_internal_defs.h` and `sanitizer_platform.h` from sanitizer code.
- Depends conceptually on NetBSD libc and kernel ABI definitions, but encodes them indirectly as sanitizer-owned declarations rather than direct type aliases.
- Uses sanitizer scalar types such as `uptr`, `u64`, `u32`, and `OFF_T`.

## Integration Points
- Included by [sanitizer_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.h) so generic POSIX code can compile against NetBSD ABI mirrors.
- Supplies the struct and constant surface consumed by interceptor code, signal handling, IPC support, ptrace support, and ioctl decoding elsewhere in `sanitizer_common`.
- The enormous ioctl and payload declaration set is specifically an integration boundary for syscall/ioctl interceptors that need stable request numbers and argument layouts.

## Risks
- The file manually mirrors a very large NetBSD ABI surface, so drift against real headers is a persistent risk.
- The header is unusually broad: ptrace, stdio internals, networking, crypto, sound, video, and many ioctl payloads all live together, which increases maintenance cost.
- `ucontext_t_sz` is not a constant and therefore requires callers to respect dynamic context sizing rather than assuming `sizeof(ucontext_t)`.
- Because most entities are only declared here, missing or inconsistent definitions in companion implementation files would fail late at link time or via compile-time assertions.

## Test/Build Signals
- The `CHECK_*` macros indicate that a companion NetBSD compilation unit is expected to assert size and offset compatibility during build.
- Successful NetBSD-targeted sanitizer builds are the primary signal that this ABI mirror still matches system headers.
- Any interceptor tests covering signals, ptrace, IPC, stdio, or ioctl handling on NetBSD indirectly validate this header’s declarations.
