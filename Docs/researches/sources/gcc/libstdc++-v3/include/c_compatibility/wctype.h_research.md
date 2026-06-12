# Research: sources/gcc/libstdc++-v3/include/c_compatibility/wctype.h

## Purpose
This header preserves the C wide-character classification header name `<wctype.h>` for C++.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C` it re-exports `wctype_t`, `wctrans_t`, the `isw*` classification functions, and the case/translation functions `towctrans`, `towlower`, `towupper`, `wctrans`, and `wctype`.

## Control Flow
The implementation is a simple include of `<cwctype>` followed by namespace-level `using` declarations.

## Dependencies
Its only direct dependency is `<cwctype>`.

## Integration Points
This wrapper is the compatibility entry point for wide-character classification APIs under the traditional C header name.

## Risks
It only remaps names, so locale-sensitive classification semantics remain entirely host-dependent.

## Test/Build Signals
Compile tests should confirm the types and functions are visible after inclusion and remain callable in C++ mode.
