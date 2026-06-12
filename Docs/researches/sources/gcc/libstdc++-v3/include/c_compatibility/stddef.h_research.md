# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stddef.h

## Purpose
This compatibility header exposes `<stddef.h>` through the C++ wrapper `<cstddef>`.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C`, it re-exports `size_t` and `ptrdiff_t`.

## Control Flow
The implementation is just an include of `<cstddef>` followed by a small `using` block.

## Dependencies
Its direct dependency is `<cstddef>`.

## Integration Points
Any code using the C header spelling in C++ mode reaches the standard C++ wrapper here.

## Risks
The wrapper is thin and delegates all semantics to `<cstddef>`.

## Test/Build Signals
Compile tests should confirm the two core typedefs remain visible after inclusion.
