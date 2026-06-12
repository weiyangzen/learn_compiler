# Research: sources/llvm-project/libcxx/include/__cxx03/__support/xlocale/__posix_l_fallback.h

## Purpose
Implements fallback POSIX `_l` locale-sensitive C functions for platforms lacking native per-locale variants.

## Important APIs/Data Structures
Provides functions such as locale-aware character classification/conversion, string collation/comparison, and time formatting wrappers with `_l` suffixes, matching the signatures libc++ locale code expects.

## Control Flow
The fallback generally ignores the explicit locale argument and calls the corresponding global-locale C function, or temporarily adapts arguments where needed. It preserves source compatibility with code written against POSIX xlocale APIs.

## Dependencies
Includes libc++ wrapped `ctype.h`, `string.h`, and `time.h`, plus `__config`.

## Integration Points
Used by libc++ locale and conversion code on platforms without complete `_l` APIs. It provides a compatibility layer rather than full per-locale semantics.

## Risks
Ignoring the locale argument is semantically weaker than true xlocale support and can be wrong in multi-locale or multithreaded code. Header selection must be limited to platforms where this degradation is acceptable or unavoidable.

## Test/Build Signals
Build tests should cover all fallback signatures used by libc++. Runtime tests should compare C-locale behavior and document that non-C explicit locales may not be honored on fallback platforms.
