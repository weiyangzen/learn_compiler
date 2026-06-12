# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_solaris.cpp

## Purpose
This file is the Solaris-specific implementation of sanitizer platform limits. It binds Solaris libc and kernel ABI facts into exported globals and then verifies that the sanitizer-owned Solaris mirror types still match the real platform layouts.

## Important APIs/Data Structures
- Global size exports such as `struct_stat_sz`, `struct_stat64_sz`, `struct_sigevent_sz`, `struct_statvfs_sz`, `struct_ifreq_sz`, `struct_sioc_sg_req_sz`, and `fpos_t_sz`.
- Constant exports including `sig_ign`, `sig_dfl`, `sig_err`, `sa_siginfo`, `shmctl_ipc_stat`, `map_fixed`, `glob_nomatch`, `wordexp_wrde_dooffs`, `af_inet`, `af_inet6`, and many Solaris `IOCTL_*` request numbers.
- Helper functions:
  - `ucontext_t_sz(void *ctx)` returns `sizeof(ucontext_t)` on Solaris.
  - `__sanitizer_in_addr_sz(int af)` selects IPv4 or IPv6 address structure size.
- Validation is performed against mirror types declared in [sanitizer_platform_limits_solaris.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_solaris.h) using `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and offset macros.

## Control Flow
1. The file activates only when `SANITIZER_SOLARIS` is true.
2. It includes a Solaris-specific header set covering networking, IPC, termios, stdio, mounts, rpc, and process metadata.
3. Namespace-scope globals are initialized directly from `sizeof(...)` and platform constants.
4. A long compile-time validation block checks that sanitizer mirror types and fields line up with `pthread`, `glob`, `addrinfo`, `hostent`, `msghdr`, `sigaction`, `ifaddrs`, `passwd`, `group`, `XDR`, `sem_t`, and others.

## Dependencies
- Pulls in many Solaris headers, especially `<rpc/xdr.h>`, `<ifaddrs.h>`, `<sys/statvfs.h>`, `<sys/sockio.h>`, and `<wordexp.h>`.
- Includes sanitizer support via `sanitizer_internal_defs.h` and `sanitizer_platform_limits_solaris.h`.
- Relies on Solaris ABI macros such as `SANITIZER_SOLARIS32` for 32-bit special cases.

## Integration Points
- Defines all externs declared by [sanitizer_platform_limits_solaris.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_solaris.h).
- Supplies the Solaris-specific ABI contract for sanitizer interceptors handling networking, IPC, signals, stdio-adjacent structures, and ioctl decoding.
- The compile-time checks protect any sanitizer code that passes mirrored Solaris structs through libc or kernel-facing APIs.

## Risks
- Solaris support is narrower than Linux support, so regressions may be less frequently exercised.
- The file still carries multiple ABI branches, including Solaris 32-bit handling, which increases the chance of stale assumptions.
- Because many values are exported as globals, mismatches here can cascade into interceptors far from this file.
- The correctness of `IOCTL_*` and struct mirrors depends on the included Solaris headers not changing incompatibly.

## Test/Build Signals
- The compile-time validation macros are the strongest signal and should fail fast if Solaris headers drift.
- Successful Solaris sanitizer builds validate both the exported globals and mirror layouts.
- Any Solaris runtime tests around signals, networking, IPC, and ioctl-heavy interceptors indirectly cover this file.
