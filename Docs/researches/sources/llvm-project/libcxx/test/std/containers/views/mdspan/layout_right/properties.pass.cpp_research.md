# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/layout_right/properties.pass.cpp

## Purpose
Tests static and runtime mapping property observers for `std::layout_right::mapping`: unique, exhaustive, and strided.

## Important APIs/Data Structures
`std::layout_right::mapping`, `std::extents`, `std::layout_left`, `std::layout_right`, `std::layout_stride`, mapping observers (`extents`, `required_span_size`, `stride`, property queries), constructors, comparisons, and type traits/concepts.

## Control Flow
The file checks `is_always_*` static functions and `is_*` runtime member functions on representative mapping instances in constexpr-capable helpers.

## Dependencies
Includes `cassert`, `cstddef`, `mdspan`, `utility`, `test_macros.h`. Local helpers appear where needed: `ConvertibleToIntegral.h` for constrained index arguments and `CustomTestLayouts.h` for layout_stride comparison doubles.

## Integration Points
Part of libc++ mdspan layout conformance tests for `layout_right`; lit standard-version annotations limit execution to modes with mdspan support, and verify files are expected negative compile tests.

## Risks
Layout mapping contracts combine compile-time constraints with arithmetic; changes can silently break rank handling, index-type representability, or left/right/stride conversion rules, so both type-trait and runtime arithmetic checks matter.

## Test/Build Signals
Test/build signals: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; 14 assertion-like checks; helper symbols observed: `is_always_unique`, `is_always_exhaustive`, `is_always_strided`, `is_unique`, `is_exhaustive`, `is_strided`, `test_layout_mapping_right`, `test`, `main`.
