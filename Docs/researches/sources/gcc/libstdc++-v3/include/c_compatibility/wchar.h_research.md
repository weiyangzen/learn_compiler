# Research: sources/gcc/libstdc++-v3/include/c_compatibility/wchar.h

## Purpose
This header adapts the wide-character C API under the `<wchar.h>` name for C++.

## Important APIs/Data Structures
It includes `<cwchar>`, re-exports `mbstate_t` unconditionally under `_GLIBCXX_NAMESPACE_C`, and when `_GLIBCXX_USE_WCHAR_T` is enabled it re-exports `wint_t` plus a broad wide-character API surface: wide I/O, conversion, string, memory, and time-formatting functions. Additional APIs such as `wcstof`, `vfwscanf`, `vswscanf`, `vwscanf`, `wcstold`, `wcstoll`, and `wcstoull` are gated by configuration macros.

## Control Flow
The wrapper adds a small unconditional export set first, then a much larger `_GLIBCXX_USE_WCHAR_T` branch. Inside that branch, a few functions are included only when the host capabilities macros say the underlying C library supports them.

## Dependencies
Its direct dependency is `<cwchar>`.

## Integration Points
This is the main compatibility surface for wide-character C APIs in C++ mode. It depends on the host's wide-character support level and libstdc++ configuration to decide what can be safely re-exported.

## Risks
The header's surface is highly configuration-dependent. It also contains an apparently unusual export spelling, `wcsncmmp`, which looks like it may be a typo relative to the standard `wcsncmp`; that makes this wrapper worth extra scrutiny because it could break consumers or indicate a source-import issue. More generally, wide-character support varies significantly by host.

## Test/Build Signals
Compile tests should verify visibility of the core wide-character types and functions, plus optional scanning and C99 conversion APIs on supporting targets. A targeted check around the `wcsncmmp` spelling is especially important.
