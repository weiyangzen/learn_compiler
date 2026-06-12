# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_platform.h

## Purpose
`sanitizer_platform.h` is the central compile-time platform classification header for libsanitizer. It turns compiler predefined macros into the normalized `SANITIZER_*` feature matrix that the rest of sanitizer_common uses to choose OS-specific code paths, ABI assumptions, allocator models, symbolizer behavior, and portability workarounds.

## Important APIs/data structures
The file is entirely macro-driven. Core OS selectors include `SANITIZER_LINUX`, `SANITIZER_GLIBC`, `SANITIZER_FREEBSD`, `SANITIZER_NETBSD`, `SANITIZER_APPLE`, `SANITIZER_WINDOWS`, `SANITIZER_ANDROID`, `SANITIZER_FUCHSIA`, `SANITIZER_SOLARIS`, `SANITIZER_HAIKU`, and `SANITIZER_WASI`. Higher-level aggregations include `SANITIZER_POSIX`, `SANITIZER_WORDSIZE`, and `FIRST_32_SECOND_64`.

Architecture and ABI selectors cover `SANITIZER_X32`, `SANITIZER_X64`, `SANITIZER_I386`, `SANITIZER_MIPS*`, `SANITIZER_S390*`, `SANITIZER_SPARC*`, `SANITIZER_PPC*`, `SANITIZER_ARM`, `SANITIZER_ARM64`, `SANITIZER_RISCV64`, and `SANITIZER_LOONGARCH64`. Later policy macros derive sanitizer runtime behavior from those selectors, including `SANITIZER_CAN_USE_ALLOCATOR64`, `SANITIZER_POINTER_FORMAT_LENGTH`, `SANITIZER_NON_UNIQUE_TYPEINFO`, `SANITIZER_NLDBL_VERSION`, `SANITIZER_SUPPRESS_LEAK_ON_PTHREAD_EXIT`, `SANITIZER_MADVISE_DONTNEED`, `SANITIZER_CACHE_LINE_SIZE`, `SANITIZER_SYMBOLIZER_MARKUP`, `SANITIZER_SUPPORTS_INIT_FOR_DLOPEN`, `SANITIZER_SUPPORTS_THREADLOCAL`, `SANITIZER_START_BACKGROUND_THREAD_IN_ASAN_INTERNAL`, and `SANITIZER_TERMIOS_IOCTL_CONSTANTS`.

## Control flow
Control flow is preprocessor-only and layered. The header first rejects unsupported operating systems with a hard `#error`. It then optionally includes `<features.h>` to expose glibc feature macros without breaking Android assembly builds. The next phase normalizes OS detection, then derives aggregate properties such as POSIX support and word size. After that it resolves architecture and ABI subtleties, including x32, PowerPC v1/v2 ABI splits, and Solaris 32-bit handling.

The final phase translates those raw platform facts into sanitizer policies: whether the 64-bit allocator model is safe, which `madvise` flavor should be used, how pointer formatting should be sized, whether thread-local storage or dlopen-compatible initialization is supported, and which libc-specific workarounds must be enabled. Downstream headers consume these macros directly, so every later sanitizer compile-time decision flows through this file.

## Dependencies
The header depends primarily on compiler predefined macros and, on Apple targets, `<TargetConditionals.h>`. On glibc targets it conditionally includes `<features.h>` to obtain `__GLIBC__` and version predicates. It does not depend on sanitizer runtime code, but it forms a prerequisite for most sanitizer headers because they need a consistent OS and architecture vocabulary.

## Integration points
This file is the root contract for platform selection across sanitizer_common. `sanitizer_platform_interceptors.h` uses its `SANITIZER_*` results to decide which libc calls can be intercepted. Platform-limits headers and compilation units use it to gate OS-specific declarations. Runtime subsystems such as allocators, symbolization, leak suppression, and thread-local storage support rely on the derived policy macros rather than repeating raw compiler checks.

## Risks
Because the file centralizes ABI assumptions, a wrong macro here causes broad silent misconfiguration rather than a localized failure. The `SANITIZER_CAN_USE_ALLOCATOR64` logic is especially sensitive on unusual 64-bit platforms, and the comments explicitly warn that unsupported address-space layouts may require overriding the default. The glibc version-specific `SANITIZER_TERMIOS_IOCTL_CONSTANTS` and long-double symbol-version handling also encode moving libc behavior, so stale assumptions here can break interception or build compatibility after toolchain updates.

## Test/build signals
The strongest build signal is the early unsupported-OS `#error`, which forces unknown targets to fail during preprocessing instead of compiling with partial support. Comments around allocator64, long-double symbol versions, and glibc 2.41 termios handling show this file is maintained against specific toolchain regressions. There are no runtime tests in the header itself, but widespread inclusion means any inconsistency typically surfaces quickly as configuration-dependent compile failures or missing-feature regressions in downstream sanitizer tests.
