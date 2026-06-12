# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_platform_interceptors.h

## Purpose
This header customizes sanitizer common interceptor selection for HWASan. It disables a large set of common interceptors that HWASan does not use or does not want enabled through the generic platform matrix.

## Important APIs/Data Structures
The file is almost entirely a list of `#undef SANITIZER_INTERCEPT_*` followed by `#define SANITIZER_INTERCEPT_* 0`. It includes `sanitizer_common/sanitizer_platform_interceptors.h` first, then overrides many libc, pthread, syscall, networking, locale, stdio, filesystem, crypto, and allocator-related interceptor toggles.

## Control Flow
There is no runtime control flow. Preprocessor control flow determines which common interceptor code expands in `hwasan_interceptors.cpp`.

## Dependencies
It depends on sanitizer common platform-interceptor definitions. Its macro names must match sanitizer common interceptor include files.

## Integration Points
`hwasan_interceptors.cpp` includes this header before including sanitizer common interceptor fragments. It is a build-time policy layer for HWASan's interception footprint.

## Risks
Overriding the wrong macro can silently include or exclude interceptors, changing runtime behavior and ABI coverage. The list must be maintained as sanitizer common adds new interceptor toggles.

## Test/Build Signals
Build success of `hwasan_interceptors.cpp` is the first signal. Runtime interceptor tests and symbol checks reveal whether intended interceptors are present or absent.
