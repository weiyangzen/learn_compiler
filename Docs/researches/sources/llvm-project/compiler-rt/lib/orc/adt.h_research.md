# Research: sources/llvm-project/compiler-rt/lib/orc/adt.h

## Purpose
This header provides small ORC runtime abstract data types, currently a lightweight `span` substitute for pre-C++20 builds.

## Important APIs/Data Structures
`dynamic_extent` mirrors `std::dynamic_extent`. `template <typename T, std::size_t Extent = dynamic_extent> class span` provides type aliases, `extent`, constructors from pointer/count and C arrays, `begin`, `end`, `data`, `operator[]`, `size`, and `empty`.

## Control Flow
There is no runtime branching beyond simple accessors. The constructors store a raw pointer and size; iteration is pointer-based.

## Dependencies
The file includes `<cstring>`, `<limits>`, `<ostream>`, and `<string>`, though this specific `span` implementation mainly requires size and numeric limit support.

## Integration Points
The header is listed as an ORC common implementation header in the ORC CMake file. Other ORC runtime headers/sources can use `orc_rt::span` instead of depending on C++20 `std::span` or LLVM's `ArrayRef`.

## Risks
This is a minimal span: it does not enforce static extent, bounds-check indexing, support const conversion helpers, or model the full C++20 `std::span` API. Users must ensure pointed-to storage outlives the span.

## Test/Build Signals
Compilation of ORC runtime sources using `orc_rt::span` is the main signal. Unit tests should verify construction from arrays and pointer/count pairs, iteration, size, empty, and element access.
