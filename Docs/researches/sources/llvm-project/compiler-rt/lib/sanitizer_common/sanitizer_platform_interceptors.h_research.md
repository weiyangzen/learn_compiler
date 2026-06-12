# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_interceptors.h

## Purpose
`sanitizer_platform_interceptors.h` defines the platform matrix for sanitizer libc and system-call interceptors. It answers whether a named interceptor should be built for the current target, using a large set of `SANITIZER_INTERCEPT_*` macros derived from OS, libc, architecture, SDK, and deployment-target information.

## Important APIs/data structures
The public surface is macro-based. First, the file maps `SANITIZER_*` platform macros to shorter `SI_*` predicates such as `SI_POSIX`, `SI_WINDOWS`, `SI_LINUX_NOT_ANDROID`, `SI_GLIBC`, `SI_ANDROID`, `SI_FREEBSD`, `SI_NETBSD`, `SI_LINUX`, `SI_MAC`, `SI_IOS`, `SI_IOSSIM`, `SI_WATCHOS`, `SI_TVOS`, `SI_FUCHSIA`, `SI_SOLARIS`, and `SI_NOT_AIX`.

The main API is the set of `SANITIZER_INTERCEPT_*` feature macros. They cover string and memory functions, I/O, file APIs, `stat` variants, time and locale APIs, networking, sockets, process and thread APIs, signal APIs, directory and filesystem APIs, mmap and malloc-family APIs, NetBSD and FreeBSD extensions, ioctl-related interfaces, random and entropy APIs, `qsort`/`bsearch`, and newer allocation functions such as `free_sized` and `free_aligned_sized`.

The file also defines SDK/deployment helper predicates for macOS, such as `SI_MAC_SDK_10_15_AVAILABLE`, `SI_MAC_DEPLOYMENT_BELOW_10_7`, `SI_MAC_DEPLOYMENT_BELOW_10_10`, and `SI_MAC_OS_DEPLOYMENT_MIN_13_00`.

## Control flow
The header starts by including glibc version helpers, internal definitions, and `sanitizer_platform.h`. It derives `SI_*` predicates and rejects an impossible Windows-plus-POSIX combination. On POSIX targets it includes platform-limits headers so size and availability predicates such as `SANITIZER_HAS_STAT64` are visible.

For Apple builds, it includes `<Availability.h>` and conditionally weak-imports `aligned_alloc` when the SDK supports macOS 10.15, allowing the runtime to link against newer SDKs while still loading on older systems. The rest of the file is a compile-time decision table: each `SANITIZER_INTERCEPT_*` macro is assigned a boolean expression over platform predicates, libc version checks, architecture checks, and deployment macros. At the end, downstream builds may define `SANITIZER_OVERRIDE_INTERCEPTORS` and provide `sanitizer_intercept_overriders.h` to replace selected decisions.

## Dependencies
The file depends on `sanitizer_glibc_version.h`, `sanitizer_internal_defs.h`, and `sanitizer_platform.h`. POSIX builds also include `sanitizer_platform_limits_freebsd.h`, `sanitizer_platform_limits_netbsd.h`, `sanitizer_platform_limits_posix.h`, and `sanitizer_platform_limits_solaris.h`. Apple-specific logic depends on `<Availability.h>` and the SDK deployment macros. Several expressions depend on glibc version predicates such as `__GLIBC_PREREQ`.

## Integration points
Interceptor implementation files use these macros to include, exclude, or specialize wrappers for libc and OS APIs. The platform-limits headers included here provide the ABI constants and mirror structs those interceptors need once enabled. This file is therefore the bridge between generic sanitizer interceptors and platform-specific ABI support.

It also integrates with downstream users through `SANITIZER_OVERRIDE_INTERCEPTORS`, which allows a build to include `sanitizer_intercept_overriders.h` and selectively change interceptor availability without editing this file.

## Risks
The main risk is enabling an interceptor where the symbol, ABI, or header contract is not actually available. That can cause link failures, compile failures, or runtime interception of an incompatible function signature. The opposite risk is disabling an interceptor on a platform where sanitizer correctness expects it, leaving memory accesses, synchronization, or allocation behavior uninstrumented.

The macro table is broad and contains many special cases: Android exclusions, glibc-only 64-bit variants, FreeBSD and NetBSD extensions, Solaris 32-bit alternatives, Apple SDK and deployment gates, AIX exclusions, and ELF-only weak-symbol handling for sized deallocation. These special cases are maintenance-sensitive as libc and SDK versions evolve.

## Test/build signals
Build signals include successful compilation and linking of interceptor sources for each supported target and SDK combination. Runtime sanitizer test suites validate that enabled interceptors resolve and behave correctly, while unsupported APIs should compile out cleanly. The weak-import `aligned_alloc` path and override header path are important edge signals because they exercise symbol availability rather than just preprocessor logic.
