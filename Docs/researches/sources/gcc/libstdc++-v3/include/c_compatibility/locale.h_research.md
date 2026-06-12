# Research: sources/gcc/libstdc++-v3/include/c_compatibility/locale.h

## Purpose
This header provides the traditional C locale API name `<locale.h>` while sourcing it from `<clocale>`.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C` it re-exports the C locale data structure `lconv` and the functions `setlocale` and `localeconv`.

## Control Flow
The file includes `<clocale>` and, when the C compatibility namespace is active, adds `using std::...` declarations for the small C locale surface.

## Dependencies
Its only direct dependency is `<clocale>`.

## Integration Points
It is the entry point for code that expects the C locale API through `<locale.h>` in a C++ translation unit.

## Risks
The wrapper does not normalize locale behavior; it only moves names. Runtime semantics still depend on the host locale implementation.

## Test/Build Signals
Compile tests should ensure the C names are visible and the `lconv` type is reachable after including `<locale.h>`.
