# Research: sources/llvm-project/libcxx/include/__iterator/next.h

## Purpose
Implements classic `std::next` and C++20 `std::ranges::next`.

## Important APIs/Data Structures
Defines `next(iter, n=1)` and ranges CPO overloads for one step to next, distance, bound, and distance-plus-bound forms.

## Control Flow
Classic next copies the iterator then calls `std::advance`. Ranges next copies then delegates to `ranges::advance` and returns the moved iterator.

## Dependencies
Uses `advance`, iterator concepts, incrementable traits, iterator_traits, and enable_if. Observed includes in this header: `__config`, `__iterator/advance.h`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iterator_traits.h`, `__type_traits/enable_if.h`. Feature/availability gates observed: C++20.

## Integration Points
Convenience utility used by algorithms and user code to compute advanced iterators without mutating the original.

## Risks
Must preserve copy-by-value behavior and constraints; negative distances rely on `advance` bidirectional checks.

## Test/Build Signals
Cover input, bidirectional, random-access, bounded sentinel overloads, negative distances where valid, constexpr use, and original iterator non-mutation.
