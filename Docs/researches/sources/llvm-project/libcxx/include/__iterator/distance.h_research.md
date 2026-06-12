# Research: sources/llvm-project/libcxx/include/__iterator/distance.h

## Purpose
Implements classic `std::distance` and C++20 `std::ranges::distance`.

## Important APIs/Data Structures
Public APIs are `distance(first,last)` and `ranges::distance` overloads for iterator/sentinel and range inputs. Internal `__distance` is tag-dispatched for input versus random-access iterators.

## Control Flow
Classic distance loops for input iterators and subtracts for random-access iterators. Ranges distance subtracts immediately for sized sentinels/ranges and otherwise counts increments until the sentinel.

## Dependencies
Uses iterator concepts, access functions, iterator_traits, and incrementable traits. Observed includes in this header: `__algorithm/for_each_segment.h`, `__concepts/same_as.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iterator_traits.h`, `__iterator/segmented_iterator.h`, `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/size.h`, `__type_traits/decay.h`, `__type_traits/enable_if.h`, `__type_traits/remove_cvref.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Used by algorithms, range adaptors, and iterator utilities such as `advance`, `next`, and `prev`.

## Risks
Linear counting must terminate only for valid ranges; sized-sentinel subtraction must preserve signed difference type. Dispatch mistakes can affect complexity guarantees.

## Test/Build Signals
Cover input and random-access iterators, sized and unsized sentinels, sized ranges, non-sized ranges, constexpr use, and large/negative distance behavior where applicable.
