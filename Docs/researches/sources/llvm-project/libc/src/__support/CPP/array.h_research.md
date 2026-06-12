# Research: sources/llvm-project/libc/src/__support/CPP/array.h

## Purpose
Implements a small fixed-size array container analogous to `std::array`.

## Important APIs/Data Structures
`cpp::array<T, N>` exposes `Data`, iterators, reverse iterators, `data`, `front`, `back`, `operator[]`, `size`, `empty`, and begin/end variants.

## Control Flow
No dynamic flow; methods directly index the fixed storage and construct reverse iterators from begin/end.

## Dependencies
Depends on `iterator.h`, `<stddef.h>`, and libc macros.

## Integration Points
Used by support components that need aggregate fixed storage with iterator APIs.

## Risks
`N == 0` is rejected, unlike some standard-library edge cases. Bounds are unchecked.

## Test/Build Signals
CMake target `array`; tests should compile iterator, const iterator, reverse iterator, and aggregate access cases.
