# Research: sources/gcc/libstdc++-v3/include/bits/requires_hosted.h

## Purpose
This header is a compile-time guard used by hosted-only libstdc++ facilities. It exists to fail fast when a header that requires a hosted implementation is included in freestanding mode.

## Important APIs and Data Structures
- There are no runtime APIs or data structures.
- The only functional element is a preprocessor check of `_GLIBCXX_HOSTED`.

## Control Flow
- The file includes `bits/c++config.h`.
- If `_GLIBCXX_HOSTED` is false, preprocessing stops with `#error "This header is not available in freestanding mode."`
- Otherwise the header contributes nothing further.

## Dependencies
- Sole dependency is `bits/c++config.h`, which defines the hosted/freestanding configuration macros for the library build.

## Integration Points
- Other internal headers can include this file to assert a hosted environment before exposing APIs that depend on OS services, locales, threads, or other non-freestanding facilities.
- The file is documented under `@headername{version}`, so it is part of feature/configuration plumbing rather than a standalone library facility.

## Risks
- The header guard names `_REQUIRES_FREESTANDING_H` even though the file enforces hosted mode; that is harmless but easy to misread during maintenance.
- Because the mechanism is preprocessor-only, misuse appears as a build failure rather than a recoverable library error.

## Test and Build Signals
- Behavior is purely configuration-driven and should be validated in hosted vs freestanding build configurations.
- There is no runtime test surface; the important signal is that unsupported inclusions fail deterministically at compile time.
