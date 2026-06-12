# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.subrange/advance.pass.cpp

## Purpose
This test validates `std::ranges::subrange::advance`. It checks that advancing updates the begin iterator and, for sized subranges, updates stored size consistently.

## Important APIs/Data Structures
The main APIs are `subrange::advance`, `subrange::begin`, `subrange::end`, and `subrange::size`. It uses iterator/sentinel fixtures from `types.h`.

## Control Flow
The test constructs subranges over `globalBuff`, advances them by positive and possibly negative distances depending on iterator category, then checks begin position and size. Runtime and constexpr paths verify behavior.

## Dependencies
It depends on `<ranges>`, assertions, and `types.h` in the same directory. `types.h` provides forward, bidirectional, sized, and convertible iterator cases.

## Integration Points
`advance` is one of the primitive mutating operations used by consumers that treat `subrange` as a cursor pair. It interacts with sized storage and sentinel arithmetic.

## Risks
Incorrect size adjustment can desynchronize begin/end/size. Iterator-category-specific behavior, especially negative advancement, is a common edge case.

## Test/Build Signals
The pass signal is compile and runtime success, including constant-evaluation checks. Assertion failures identify begin movement or size bookkeeping defects.
