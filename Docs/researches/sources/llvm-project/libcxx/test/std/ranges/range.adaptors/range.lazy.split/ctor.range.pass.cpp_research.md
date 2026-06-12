# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/ctor.range.pass.cpp

## Purpose
Covers the constructor that takes a range and a delimiter element for `lazy_split_view`.

## Important APIs/Data Structures
Defines `ElementWithCounting`, `RangeWithCounting`, and `StrView`; uses `test_convertible` and `TEST_STD_VER` to check C++23 explicitness changes.

## Control Flow
The test constructs split views from `std::string`, `StrView`, lvalue/rvalue counted ranges, and counted delimiter elements, verifying base equality and copy/move counts. It also rejects invalid constructor argument pairs.

## Dependencies
Depends on `<ranges>`, `<string>`, `<string_view>`, `<type_traits>`, `<utility>`, assertions, `test_convertible.h`, `test_macros.h`, and local `types.h`.

## Integration Points
Integrates `views::all_t<Range>` and `single_view<range_value_t<Range>>` construction paths.

## Risks
Risks include wrong explicitness before/after C++23, copying rvalue ranges unnecessarily, or constructing the pattern from the wrong element category.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` are the signal, with GCC move-count caveats noted.
