# Research: sources/llvm-project/libcxx/test/std/ranges/range.req/range.refinements/viewable_range.compile.pass.cpp

## Purpose
This file validates `std::ranges::viewable_range`. It checks when a range can be safely converted into a view, especially across lvalue/rvalue and move-only cases.

## Important APIs/Data Structures
The central API is `std::ranges::viewable_range`. Local types include ranges that are views, non-view movable ranges, non-movable ranges, initializer lists, arrays, and incomplete-type pointer holders.

## Control Flow
The test is a detailed compile-time truth table. It uses `static_assert` to encode expected results for each type and cv/ref qualification.

## Dependencies
It depends on `<ranges>`, `<type_traits>`, `test_iterators.h`, and `test_range.h`. It also depends on `std::ranges::view`, constructibility, and movability concepts.

## Integration Points
`viewable_range` controls range adaptor entry points such as `views::all` and pipeable adaptors. This file protects lifetime-sensitive acceptance rules.

## Risks
The largest risks are accepting rvalue initializer lists or non-borrowed temporaries, and rejecting valid lvalue ranges. Constructibility of view types from references is another subtle boundary.

## Test/Build Signals
Compile success means all encoded acceptance and rejection cases match the standard. A failed assertion identifies a lifetime or view conversion regression.
