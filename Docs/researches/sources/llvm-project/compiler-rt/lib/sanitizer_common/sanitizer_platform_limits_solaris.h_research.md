# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_solaris.h

## Purpose
Declares Solaris-specific sanitizer ABI mirrors and exported platform constants. It lets sanitizer interceptors reason about Solaris libc structures, signal types, socket data, SysV IPC, directory entries, word expansion, XDR, and ioctl requests using sanitizer-owned types.

## Important APIs/Data Structures
- Size exports include core process, pthread, time, filesystem, socket, statvfs, signal, termios, multicast-route, and `fpos_t` structures.
- ABI mirrors include `__sanitizer_sem_t`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_XDR`, passwd/group/time structures, `__sanitizer_msghdr`, `__sanitizer_cmsghdr`, `__sanitizer_dirent`, `__sanitizer_dirent64`, `__sanitizer_sigset_t`, `__sanitizer_siginfo`, `__sanitizer_sigaction`, kernel sigaction mirrors, `__sanitizer_dl_phdr_info`, resolver/socket types, `__sanitizer_glob_t`, `__sanitizer_wordexp_t`, and `__sanitizer_ifconf`.
- Constants cover signal handler sentinels, `SA_SIGINFO`, address families, XDR operation values, glob/wordexp values, `PATH_MAX`, `MAP_FIXED`, SysV shared-memory sentinel constants, ioctl decoding macros, selected ioctl request exports, and `SEGV_*` codes.
- Defines `SANITIZER_HAS_STRUCT_FILE 0`, meaning Solaris code treats `FILE` as opaque in this layer.
- Provides `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET` macros for the companion implementation.

## Control Flow
The header is declarative and gated by `SANITIZER_SOLARIS`. It uses preprocessor branches for `_LP64`, `SANITIZER_SOLARIS32`, `_FILE_OFFSET_BITS`, and sparc variants to select layouts and padding. `__sanitizer_in_addr_sz` and `ucontext_t_sz` are declared for implementation in the `.cpp`.

## Dependencies
- Includes `sanitizer_internal_defs.h` and `sanitizer_platform.h`.
- Depends on sanitizer integer aliases and Solaris-specific platform macros.
- The declared constants and sizes must be defined by `sanitizer_platform_limits_solaris.cpp`.

## Integration Points
`sanitizer_posix.h` includes this header on POSIX builds, while Solaris interceptors use the types to validate buffers and decode ABI fields. The signal runtime uses `__sanitizer_sigaction` and exported handler constants. Socket, resolver, glob/wordexp, XDR, SysV IPC, and ioctl interceptors rely on the mirrored structures and exported sizes.

## Risks
- Manual Solaris ABI mirrors can drift with OS releases or differ between 32-bit, 64-bit, and sparc variants.
- Several shared-memory constants are simplified to `-1` for generic code; callers must not treat them as valid Solaris operations.
- The `FILE` type is opaque here, so any interceptor needing Solaris `FILE` internals would require new platform work.
- Ioctl bit layout differs from Linux/NetBSD; using generic constants without the Solaris `IOC_*` definitions would decode requests incorrectly.

## Test/Build Signals
The companion `.cpp` must build cleanly on Solaris so all `CHECK_*` validations fire. Runtime tests should cover signal interception, socket address sizing, resolver structures, directory reads, glob/wordexp, XDR, SysV IPC, stat/statvfs, and representative ioctl handlers.
