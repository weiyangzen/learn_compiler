# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_freebsd.cpp

## Purpose
`sanitizer_platform_limits_freebsd.cpp` materializes FreeBSD-specific ABI facts for libsanitizer. It computes runtime-accessible sizes, constants, ioctl numbers, and structure-layout validation checks so sanitizer interceptors can reason about native FreeBSD types without depending on host headers at every use site.

## Important APIs/data structures
Within `namespace __sanitizer`, the file exports data symbols such as `struct_stat_sz`, `struct_rusage_sz`, `struct_mq_attr_sz`, `struct_utmpx_sz`, `struct_ifreq_sz`, `struct_termios_sz`, and many other `*_sz` variables reflecting native `sizeof` results. It also exports semantic constants like `sig_ign`, `sig_dfl`, `sig_err`, `sa_siginfo`, `map_fixed`, `af_inet`, `af_inet6`, `glob_nomatch`, `glob_altdirfunc`, `wordexp_wrde_dooffs`, `path_max`, and `__sanitizer_bufsiz`.

The substantive functions are `__sanitizer_get_link_map_by_dlopen_handle`, which uses `internal_dlinfo(..., RTLD_DI_LINKMAP, ...)` to recover a `link_map`, `__sanitizer_in_addr_sz`, which maps address family values to `in_addr` or `in6_addr` sizes, and `__sanitizer_dirsiz`, which returns `_GENERIC_DIRSIZ(dp)` for FreeBSD `dirent` records. The file also publishes a very large list of `IOCTL_*` constants and ends with `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET` assertions for the sanitizer shadow structs declared in the paired header.

## Control flow
The entire translation unit is gated by `#if SANITIZER_FREEBSD`, so it only exists on FreeBSD builds. Inside that gate, control flow is mostly declarative: include a broad set of system headers, compute exported constants by assigning `sizeof(...)` or native macro values, and then verify that sanitizer-owned mirror types still match the platform ABI.

Only a few places have ordinary runtime branching. `__sanitizer_get_link_map_by_dlopen_handle` branches on the return code of `internal_dlinfo`, returning either the link map pointer or `nullptr`. `__sanitizer_in_addr_sz` branches on `AF_INET` versus `AF_INET6`. A compile-time `#if SOUND_VERSION >= 0x040000` switches several legacy sound-structure sizes to zero when old OSS types are unavailable. The remainder is a static ABI registry plus validation epilogue.

## Dependencies
This file depends on a large slice of FreeBSD kernel and libc headers, including networking, IPC, mount, signal, polling, termios, wordexp, utmpx, sound, ptrace, and linker interfaces. It also depends on `sanitizer_internal_defs.h`, `sanitizer_libc.h`, and `sanitizer_platform_limits_freebsd.h` for internal types, `internal_dlinfo`, and the sanitizer mirror declarations being verified.

## Integration points
The translation unit backs the `extern` declarations in `sanitizer_platform_limits_freebsd.h`; sanitizer interceptors and common runtime code read these exported constants instead of hardcoding platform ABI details. The `GET_LINK_MAP_BY_DLOPEN_HANDLE` macro in the header resolves to the helper implemented here. The ioctl, signal, address-family, directory-entry, and structure-size exports also feed generic interceptor code that must decode user buffers or validate structure layouts across system-call boundaries.

## Risks
This file is highly sensitive to OS header drift. If FreeBSD changes a struct layout, removes an ioctl, or renames a header-provided type, the validation checks near the end will fail the build, which is the intended safety mechanism but also a maintenance burden. The header set is broad enough that incidental conflicts are possible; the file already contains targeted workarounds such as `#undef IOC_DIRMASK` and a clang diagnostic suppression around `<sys/timeb.h>`. The large exported ioctl catalog also risks lagging behind new kernel interfaces or retaining stale constants.

## Test/build signals
The strongest signals are the many `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET` assertions, which make ABI mismatches fail at compile time. The `SOUND_VERSION` conditional shows the file is expected to build across multiple FreeBSD header vintages. There are no dedicated runtime tests here, but successful compilation on FreeBSD and passing interceptor tests that rely on `dirent`, `sigaction`, `glob_t`, `wordexp_t`, XDR, and related structures are the practical validation path.
