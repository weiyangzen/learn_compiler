# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_solaris.h

## Purpose
This header is the Solaris counterpart to the generic POSIX platform-limits headers. It declares exported size and constant variables and defines sanitizer-owned Solaris struct mirrors so the runtime can reason about Solaris ABI details without relying on raw system types everywhere.

## Important APIs/Data Structures
- Extern declarations cover structure sizes and helper values such as `struct_stat_sz`, `struct_stat64_sz`, `struct_statvfs_sz`, `struct_utmpx_sz`, `struct_ifreq_sz`, `sig_ign`, `map_fixed`, `glob_nomatch`, and `IOCTL_*` request identifiers.
- Key mirror types include `__sanitizer_sem_t`, `__sanitizer_ipc_perm`, `__sanitizer_shmid_ds`, `__sanitizer_iovec`, `__sanitizer_ifaddrs`, `__sanitizer_XDR`, `__sanitizer_passwd`, `__sanitizer_group`, `__sanitizer_msghdr`, `__sanitizer_cmsghdr`, `__sanitizer_dirent`, `__sanitizer_sigaction`, `__sanitizer_addrinfo`, `__sanitizer_glob_t`, `__sanitizer_wordexp_t`, and `__sanitizer_ifconf`.
- The header defines Solaris ioctl encoding helpers `IOC_*` and associated extraction macros such as `IOC_DIR`, `IOC_TYPE`, `IOC_NR`, and `IOC_SIZE`.
- Validation macros `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET` are published for the companion implementation file.

## Control Flow
This file contains no runtime algorithm. Its structure is:
1. Enable only under `SANITIZER_SOLARIS`.
2. Declare globals and helper functions used across the sanitizer runtime.
3. Provide Solaris-specific struct mirrors, including 32-bit and 64-bit layout differences where necessary.
4. Define ioctl bitfield macros and compile-time validation macros used by the `.cpp` file.

## Dependencies
- Includes `sanitizer_internal_defs.h` and `sanitizer_platform.h`.
- Uses sanitizer integer and pointer abstractions such as `u64`, `u32`, and `uptr`.
- Depends on Solaris ABI conventions such as `_LP64`, `SANITIZER_SOLARIS32`, and Solaris-specific socket/ioctl semantics.

## Integration Points
- Included from [sanitizer_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_posix.h), making Solaris ABI mirror types available to common POSIX runtime code.
- Paired with [sanitizer_platform_limits_solaris.cpp](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_solaris.cpp), which defines the externs and validates the layouts.
- Supplies Solaris-facing struct contracts for interceptors in networking, word expansion, signal handling, IPC, and ioctl handling.

## Risks
- The header manually mirrors Solaris libc and kernel interfaces, so stale field order or type width assumptions would be hard failures for interceptors.
- It intentionally exposes libc-adjacent layouts like `glob_t`, `wordexp_t`, and signal structures, which tend to be sensitive to ABI changes.
- The ioctl constant list is explicit rather than derived, so request-number churn must be maintained carefully.
- The `IOC_SIZE` logic has a sparc-specific branch, which is a localized but subtle portability hazard.

## Test/Build Signals
- The validation macros show that build-time structural verification is expected in the companion implementation.
- Solaris-targeted compilation is the main signal that active branches and definitions are still coherent.
- Runtime Solaris tests around signals, sockets, ioctl interception, and IPC would all depend on this header’s correctness.
