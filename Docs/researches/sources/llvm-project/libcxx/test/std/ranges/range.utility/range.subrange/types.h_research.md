# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.subrange/types.h

## Purpose
This header provides shared fixtures for the `std::ranges::subrange` test directory. It defines iterator, sentinel, range, and subrange aliases used to exercise construction, conversion, sizing, and borrowing behavior.

## Important APIs/Data Structures
Important fixtures include `globalBuff`, `InputIter`, `ForwardIter`, `BidirIter`, `MoveOnlyForwardIter`, `SizedSentinelForwardIter`, `ConvertibleForwardIter`, `ConditionallyConvertibleBase`, and several borrowed range structs. It also defines aliases such as `ForwardSubrange`, `SizedIntPtrSubrange`, `ConvertibleForwardSubrange`, and different-sentinel subranges.

## Control Flow
The header has no runtime control flow beyond constexpr member functions and operators. It declares controlled iterator operations and range begin/end members for use by the tests.

## Dependencies
It includes `<cstddef>`, `<iterator>`, `<ranges>`, `<type_traits>`, `test_macros.h`, and `test_iterators.h`. It specializes `std::ranges::enable_borrowed_range` for selected helper ranges.

## Integration Points
Every subrange test in this work item depends on this header for consistent endpoint behavior. It is the local model of edge cases such as move-only iterators, convertible sentinels, and borrowed non-common ranges.

## Risks
Because many tests share these fixtures, an accidental change can alter multiple test meanings at once. Some iterator operations are declared but not defined because tests only need type/concept behavior; using them in new runtime code could create link errors.

## Test/Build Signals
The header itself is validated by the tests that include it. Compile failures usually indicate broken iterator concept modeling or borrowed-range specializations.
