# Research: sources/llvm-project/libcxx/include/__format/fmt_pair_like.h

## Purpose
This C++23 internal header defines the exposition-style concept libc++ uses to decide whether a range element should be treated as pair-like for range formatting. It intentionally differs from the standard's tuple-like exposition concept and only models the narrower formatting rule.

## Important APIs/Data Structures
- `std::__fmt_pair_like<T>` is true for specializations of `std::pair` and for `std::tuple` specializations whose `tuple_size_v` is 2.
- It uses `__is_specialization_v`, forward declarations for `pair` and `tuple`, and `tuple_size`.

## Control Flow
There is no runtime control flow. Constraint evaluation checks the type template origin first, then checks tuple arity only for tuple specializations.

## Dependencies
The header depends on libc++ config, pair and tuple forward declarations, `tuple_size`, and the internal specialization-detection trait. It is compiled only for `_LIBCPP_STD_VER >= 23`.

## Integration Points
Range formatter code uses this concept when selecting map-like or pair-like formatting behavior, especially for elements that should render as key/value pairs rather than plain sequence items.

## Risks
The concept deliberately excludes arbitrary tuple-like user types, so changing it to match a broader tuple-like concept would affect overload resolution and range formatting categories. The comment notes a future test need around P2165 interactions.

## Test/Build Signals
C++23 format/range-format tests should assert true for `pair<T, U>` and `tuple<T, U>`, false for other tuple arities, and false for non-specialization tuple-like types unless the standard rule changes.
