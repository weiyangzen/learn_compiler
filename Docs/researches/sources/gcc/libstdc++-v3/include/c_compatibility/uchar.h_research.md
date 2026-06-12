# Research: sources/gcc/libstdc++-v3/include/c_compatibility/uchar.h

## Purpose
This header provides the C Unicode conversion header name `<uchar.h>` for C++ users.

## Important APIs/Data Structures
After including `<cuchar>`, it conditionally re-exports the UTF-8 conversion functions `mbrtoc8` and `c8rtomb` when char8 support and the relevant configuration macros are present. It also re-exports `mbrtoc16`, `c16rtomb`, `mbrtoc32`, and `c32rtomb` when `_GLIBCXX_USE_C11_UCHAR_CXX11` is enabled.

## Control Flow
The file uses `_GLIBCXX_NAMESPACE_C` as the outer gate. Inside that it has one branch for char8-based APIs and another for the C11 UTF-16/UTF-32 conversion APIs, both driven by configuration macros rather than unconditional exports.

## Dependencies
Its only direct dependency is `<cuchar>`.

## Integration Points
This is the compatibility layer between C-style Unicode conversion header naming and libstdc++'s `<cuchar>` support. It is also one of the places where char8_t-related configuration shows through directly.

## Risks
Visibility depends on several finely grained configuration macros, so the exported API can vary across targets and language modes. Consumers should not assume `mbrtoc8` exists unless the char8 gates are satisfied.

## Test/Build Signals
Compile tests should cover C++11, C++20, and targets with and without char8 support to verify the conditional exports.
