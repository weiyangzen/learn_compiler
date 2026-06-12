# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.subrange/borrowing.compile.pass.cpp

## Purpose
This compile-only test verifies that `std::ranges::subrange` is a borrowed range. A subrange owns only iterators/sentinels, so iterators from temporaries remain valid to the underlying sequence as far as the subrange contract is concerned.

## Important APIs/Data Structures
The key APIs are `std::ranges::subrange` and `std::ranges::enable_borrowed_range`. The test checks borrowed-range concept results for subrange instantiations.

## Control Flow
The file uses static assertions only. It has no runtime path.

## Dependencies
It depends on `<ranges>` and likely `types.h` for representative subrange aliases. Borrowed-range concept machinery supplies the result.

## Integration Points
Algorithms receiving temporary subranges should be able to return iterators instead of `dangling`. This file verifies that integration point.

## Risks
If `subrange` loses borrowed-range enablement, algorithms become less useful. If enablement is incorrectly conditional, some subrange forms may regress unexpectedly.

## Test/Build Signals
The signal is compile success. Failed assertions identify borrowed-range customization drift.
