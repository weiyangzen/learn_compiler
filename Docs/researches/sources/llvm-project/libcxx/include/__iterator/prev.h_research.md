# Research: sources/llvm-project/libcxx/include/__iterator/prev.h

## Purpose
Implements classic `std::prev` and C++20 `std::ranges::prev`.

## Important APIs/Data Structures
Defines `prev(iter, n=1)` and ranges CPO overloads for distance and distance-plus-bound forms.

## Control Flow
Classic prev copies the iterator and calls `std::advance` with negative distance. Ranges prev delegates to `ranges::advance` with negative distance, optionally using a bound sentinel.

## Dependencies
Uses `advance`, iterator concepts, incrementable traits, iterator_traits, enable_if, and move support. Observed includes in this header: `__config`, `__iterator/advance.h`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iterator_traits.h`, `__type_traits/enable_if.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Convenience utility for moving backward in bidirectional ranges without mutating the original iterator.

## Risks
Only bidirectional iterators can move backward; accepting weaker iterators would create invalid loops. Bound overload sign handling delegates to `ranges::advance`.

## Test/Build Signals
Cover bidirectional and random-access iterators, negative/positive n interpretation, bounded overloads, constexpr use, and compile-fail for input-only iterators.
