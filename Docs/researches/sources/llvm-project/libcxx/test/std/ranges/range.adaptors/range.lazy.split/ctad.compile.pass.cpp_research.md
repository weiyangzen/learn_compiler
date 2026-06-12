# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/ctad.compile.pass.cpp

## Purpose
Verifies deduction guides for `std::ranges::lazy_split_view`.

## Important APIs/Data Structures
Defines `ForwardRange`, `InputRange`, and a templated `test` helper that checks expected base and pattern view types.

## Control Flow
The file tests `(R, P)` deduction through `views::all_t` and `(R, element)` deduction through `single_view<range_value_t<R>>`, including input and forward inputs.

## Dependencies
Depends on `<ranges>` and local `types.h`/iterator helpers.

## Integration Points
Integrates direct construction deduction with adaptor construction paths.

## Risks
Risks include deducing raw non-view ranges, using the element overload for a pattern range, or failing to handle input ranges correctly.

## Test/Build Signals
Unsupported before C++20; compile-time type assertions are the signal.
