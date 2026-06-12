# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform_interceptors.h

## Purpose
`sanitizer_platform_interceptors.h` defines the platform capability matrix for libc and system-call interception. It converts the generic `SANITIZER_*` platform macros into `SI_*` shorthands and then publishes hundreds of `SANITIZER_INTERCEPT_*` feature toggles that tell individual sanitizers whether an interceptor should be compiled for a given function on a given target.

## Important APIs/data structures
The main interface is the macro set. Foundational shorthands include `SI_POSIX`, `SI_WINDOWS`, `SI_GLIBC`, `SI_ANDROID`, `SI_FREEBSD`, `SI_NETBSD`, `SI_LINUX`, `SI_MAC`, `SI_FUCHSIA`, `SI_SOLARIS`, and convenience negations such as `SI_NOT_MAC` and `SI_NOT_AIX`. The file then defines interception gates such as `SANITIZER_INTERCEPT_STRLEN`, `SANITIZER_INTERCEPT_PRINTF`, `SANITIZER_INTERCEPT_GETHOSTBYNAME_R`, `SANITIZER_INTERCEPT_IOCTL`, `SANITIZER_INTERCEPT_STAT`, `SANITIZER_INTERCEPT_DLOPEN_DLCLOSE`, and `SANITIZER_INTERCEPT_PREADV2`.

One notable API wrinkle is the Apple-specific weak import declaration for `aligned_alloc`, guarded by SDK availability logic and `SI_MAC_SDK_10_15_AVAILABLE`. The header also conditionally includes platform-limits headers for FreeBSD, NetBSD, POSIX, and Solaris so interceptor implementations can rely on matching structure layouts and constants.

## Control flow
The file starts by deriving `SI_*` boolean macros from `sanitizer_platform.h` and validating basic assumptions, such as Windows not also being POSIX. On POSIX platforms it pulls in the platform-limits headers needed by interceptors. It then handles target-specific preamble logic, especially Apple SDK deployment and weak import support for `aligned_alloc`.

After setup, the bulk of the file is a declarative decision table. Each `SANITIZER_INTERCEPT_*` macro encodes a compatibility rule in terms of the `SI_*` selectors, libc version checks, deployment minimums, or target word size. Interceptor implementation files can include this header and simply compile `#if SANITIZER_INTERCEPT_FOO` blocks, keeping platform policy centralized instead of scattered across many interceptor definitions.

## Dependencies
Direct dependencies are `sanitizer_glibc_version.h`, `sanitizer_internal_defs.h`, and `sanitizer_platform.h`. POSIX builds additionally depend on `sanitizer_platform_limits_freebsd.h`, `sanitizer_platform_limits_netbsd.h`, `sanitizer_platform_limits_posix.h`, and `sanitizer_platform_limits_solaris.h`. Apple builds include `<Availability.h>` for SDK and deployment-version tests. The macro rules also depend on glibc version predicates such as `__GLIBC_PREREQ`.

## Integration points
Every sanitizer interceptor translation unit uses this file as its build-time policy source. The header binds together low-level platform detection from `sanitizer_platform.h`, ABI/layout metadata from the platform-limits headers, and libc version knowledge from `sanitizer_glibc_version.h`. As a result, enabling or disabling an interceptor is usually done here rather than in tool-specific source files, making this header a cross-tool integration point for ASan, TSan, MSan, and related runtimes.

## Risks
The file is large and densely conditional, so duplicate or inconsistent rules are an ongoing maintenance risk. Several toggles depend on deployment or libc version details rather than just OS families; the Apple `aligned_alloc` weak import path and Linux/glibc `stat` family handling are examples where a subtle version mismatch could produce link errors or interceptors for nonexistent symbols. There is also some policy duplication such as repeated `SANITIZER_INTERCEPT_CAPSICUM`, which is harmless at preprocess time but signals that this file is easy to drift.

## Test/build signals
The explicit `#error "Windows is not POSIX!"` is a sanity guard for the derived platform matrix. Many feature toggles key off `__GLIBC_PREREQ`, Apple deployment macros, and `SANITIZER_HAS_*` capability macros, so build coverage across libc and SDK versions is important to validate this table. The file itself contains no executable tests, but its correctness is indirectly exercised whenever interceptor objects are compiled and when platform-specific sanitizer test suites confirm that only supported interceptors are present and functional.
