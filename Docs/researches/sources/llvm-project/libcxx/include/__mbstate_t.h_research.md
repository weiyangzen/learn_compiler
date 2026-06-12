# Research: sources/llvm-project/libcxx/include/__mbstate_t.h

## Purpose
Defines libc++'s internal view of `mbstate_t`, selecting the platform representation needed for multibyte conversion state.

## Important APIs/Data Structures
Provides type definitions for `mbstate_t` inside the standard namespace machinery, with platform-specific branches controlled by configuration macros.

## Control Flow
Preprocessor conditionals select the appropriate native type or structure for the target C library/platform. There is no runtime control flow.

## Dependencies
Depends on `__config` and platform feature macros supplied by the libc++ configuration layer.

## Integration Points
Used by character conversion, locale, stream, and C wide-character interfaces that need `std::mbstate_t` compatibility with the C ABI.

## Risks
ABI compatibility is the central risk: an incorrect representation breaks calls crossing between libc++ and the C library. Platform macro drift can silently select the wrong branch.

## Test/Build Signals
Build signals are platform compilation and ABI tests. Functional tests should include multibyte/wide conversion APIs and object size/alignment expectations on supported targets.
