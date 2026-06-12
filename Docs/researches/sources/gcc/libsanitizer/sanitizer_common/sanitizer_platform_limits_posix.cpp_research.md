# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cpp

## Purpose
This translation unit materializes the POSIX ABI contract for Linux, Apple, and Haiku sanitizer builds. It computes runtime-visible structure sizes and platform constants from real system headers, then uses compile-time assertions to verify that sanitizer-owned mirror types in the header still match the platform ABI.

## Important APIs/Data Structures
- Exported globals such as `struct_stat_sz`, `struct_sigaction_sz`, `struct_statfs_sz`, `struct_epoll_event_sz`, `struct_utmpx_sz`, `struct_user_regs_struct_sz`, `struct_ifreq_sz`, and hundreds of `IOCTL_*` values.
- Helpers with nontrivial logic:
  - `ucontext_t_sz(void *ctx)` handles x86 glibc extended floating-point state by inspecting the `ucontext_t` payload rather than blindly returning `sizeof(ucontext_t)`.
  - `__user_cap_data_struct_sz(void *hdrp)` switches on Linux capability header version to compute the right payload length.
  - `__sanitizer_in_addr_sz(int af)` chooses IPv4 vs IPv6 address structure size.
- The file depends on mirror definitions from [sanitizer_platform_limits_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.h), then validates them with `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET`.

## Control Flow
1. On Linux and Apple, `_FILE_OFFSET_BITS` and `_TIME_BITS` are undefined before including system headers so the file can observe libc ABI layouts rather than user remapped large-file aliases.
2. System headers are included conditionally based on OS, libc, and architecture.
3. Namespace-scope globals are initialized with `sizeof(...)` results and platform constants such as `SIG_IGN`, `MAP_FIXED`, ptrace requests, and ioctl request numbers.
4. Architecture-specific branches fill in Linux-only register structures, kernel stat sizes, capability layout sizes, and optional ioctl families.
5. The bottom half of the file runs a long set of compile-time size and offset checks to prove that the sanitizer mirror structs match real host definitions.

## Dependencies
- Depends on many platform headers: sockets, threads, signals, mounts, ptrace, ipc, epoll, sound, input, block devices, termios, and more.
- Includes sanitizer support headers: `sanitizer_common.h`, `sanitizer_internal_defs.h`, `sanitizer_platform_interceptors.h`, and `sanitizer_platform_limits_posix.h`.
- Heavily conditioned by `SANITIZER_LINUX`, `SANITIZER_APPLE`, `SANITIZER_HAIKU`, libc flavor macros, and architecture macros.

## Integration Points
- Provides the definitions for extern declarations published by [sanitizer_platform_limits_posix.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.h).
- Acts as the bridge between real system ABIs and sanitizer interceptor code, especially around syscalls, signals, `FILE`, IPC, directory iteration, and ioctl payloads.
- The compile-time checks are the safety net for any sanitizer component that passes mirrored structs across the libc boundary.

## Risks
- The file is highly architecture- and libc-sensitive; small upstream ABI changes can break assertions or silently require new conditional branches.
- The `ucontext_t_sz` path is subtle and relies on undocumented layout knowledge of x86 FP state extensions.
- Undefining `_FILE_OFFSET_BITS` and `_TIME_BITS` is necessary for ABI truth, but it makes this file intentionally different from user-compiled code and easy to misunderstand.
- The ioctl and register-size surface is large, especially on Linux, which raises maintenance burden and cross-architecture coverage risk.

## Test/Build Signals
- The many `COMPILER_CHECK` and `CHECK_*` macros are the strongest signal: incompatible ABI drift fails compilation.
- Successful sanitizer builds on Linux, Apple, and Haiku show that the mirror header and live system headers still agree.
- Runtime interceptor tests around signals, sockets, ptrace, directory APIs, stdio, and ioctl handling indirectly exercise the values produced here.
