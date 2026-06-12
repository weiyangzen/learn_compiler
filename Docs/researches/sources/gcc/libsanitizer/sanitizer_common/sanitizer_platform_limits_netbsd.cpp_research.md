# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_limits_netbsd.cpp

## Purpose
`sanitizer_platform_limits_netbsd.cpp` is the NetBSD ABI catalog and verification unit for libsanitizer. It gathers a very wide set of NetBSD kernel, libc, device, and compatibility interfaces, exports their sizes and constants through sanitizer-owned symbols, and validates that sanitizer mirror structures still match the host ABI used by NetBSD interceptor code.

## Important APIs/data structures
The file exports a large number of `__sanitizer` namespace symbols. Core helpers include `__sanitizer_get_link_map_by_dlopen_handle`, `__sanitizer_in_addr_sz`, and many general-purpose size/constants such as `struct_stat_sz`, `struct_utmpx_sz`, `struct_statvfs_sz`, `ptrace_pt_lwpstatus`, `ptrace_pt_lwpnext`, `af_inet`, `af_inet6`, `path_max`, and `__sanitizer_bufsiz`. It also publishes hundreds of `struct_*_sz` values and `IOCTL_*` constants for NetBSD device and subsystem interfaces, ranging from ptrace and networking to OSS audio, video, watchdog, KCOV, IPMI, and filesystem controls.

The file contains notable compatibility fallback definitions. If `<dev/iscsi/iscsi_ioctl.h>` is unavailable, it locally defines the `iscsi_*` parameter structures, enums, and ioctl macros. If certain NetBSD versions lack newer ptrace constants or ipfilter headers, the file provides fallback constants and substitute structure declarations. The build also validates sanitizer mirror types such as `__sanitizer_dl_phdr_info`, `__sanitizer_dirent`, `__sanitizer_sigaction`, `__sanitizer_FILE`, `__sanitizer_tm`, `__sanitizer_shmid_ds`, and `modctl_load_t` using compile-time checks.

## Control flow
The unit is active only when `SANITIZER_NETBSD` is true. Its first phase is preprocessor-heavy compatibility setup: it defines feature toggles like `_KMEMUSER`, adds missing ptrace constants for older NetBSD releases, and conditionally substitutes local declarations when optional headers such as iSCSI or ipfilter support are absent. This allows the file to compile across a spread of NetBSD configurations rather than only one kernel-userland combination.

The second phase is declarative export generation inside `namespace __sanitizer`, where the file assigns size and constant variables from native `sizeof(...)` results and header-provided macros. The final phase switches to validation: after `using namespace __sanitizer`, it performs `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, and `CHECK_SIZE_AND_OFFSET` assertions against host types and selected fields. Runtime branching is minimal and limited mostly to helpers like `__sanitizer_get_link_map_by_dlopen_handle` and `__sanitizer_in_addr_sz`; the dominant logic is compile-time compatibility management plus ABI registration.

## Dependencies
This file depends on an exceptionally broad set of NetBSD headers from `sys/`, `altq/`, `arpa/`, `crypto/`, and many `dev/` subtrees. It also relies on `sanitizer_platform.h`, `sanitizer_internal_defs.h`, `sanitizer_libc.h`, and the NetBSD platform-limits declarations that define the sanitizer mirror types being checked. Because it must expose ABI facts for many optional kernel subsystems, it uses `__has_include` and `__NetBSD_Prereq__` extensively to adapt to header-set differences.

## Integration points
The translation unit is the implementation side of NetBSD platform-limits support consumed by `sanitizer_platform_interceptors.h` and NetBSD-specific interceptors. Its exported constants let generic sanitizer code interpret NetBSD structures, ioctl requests, crypto contexts, ptrace data, and optional subsystem APIs without embedding direct system-header dependencies everywhere. The local compatibility fallbacks also integrate libsanitizer with reduced NetBSD builds where features such as iSCSI or ipfilter are omitted.

## Risks
This is a high-maintenance file because it spans many optional subsystems and NetBSD version boundaries. The fallback declarations must stay ABI-compatible with the real headers they emulate; otherwise sanitizers may compile successfully but mis-handle intercepted buffers. The huge constant surface also makes omissions or stale values likely when NetBSD adds or changes device interfaces. Because the file conditionally compiles different shapes depending on header availability and `__NetBSD_Prereq__`, test coverage across multiple NetBSD versions and build configurations matters more here than in the other platform-limits units.

## Test/build signals
The compile-time assertions near the end are the main build signals, verifying that sanitizer mirror structures match the current NetBSD headers. The dense use of `__NetBSD_Prereq__` and `__has_include` is itself a signal that successful compilation across version/configuration matrices is part of the intended validation strategy. There are no dedicated runtime tests in this file, but passing NetBSD sanitizer builds and interceptor tests that exercise ptrace, stdio layout assumptions, filesystem metadata, ioctl decoding, and optional subsystems are the effective end-to-end checks.
