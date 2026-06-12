# Research: sources/llvm-project/libcxx/include/__iterator/advance.h

## Purpose
Implements `std::advance` and the C++20 `std::ranges::advance` customization object.

## Important APIs/Data Structures
Public APIs are classic `advance(i, n)` and C++20 `ranges::advance` overloads for distance-only, bound-only, and distance-plus-bound forms. Internal helpers include tag-dispatched `__advance` and CPO type `ranges::__advance`.

## Control Flow
Classic advance dispatches by iterator category: input increments forward, bidirectional handles positive or negative movement, and random access uses `+=`. Ranges advance uses concepts to choose random-access arithmetic, sized sentinels, assignable sentinels, or iterative forward/backward loops and returns remaining distance for bounded movement.

## Dependencies
Depends on iterator concepts, traits, `iter_difference_t`, sentinel sizing, and `__convert_to_integral` for classic distance normalization. Observed includes in this header: `__assert`, `__concepts/assignable.h`, `__concepts/same_as.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iterator_traits.h`, `__type_traits/enable_if.h`, `__type_traits/is_integral.h`, `__utility/convert_to_integral.h`, `__utility/declval.h`, `__utility/move.h`, `__utility/unreachable.h`, `limits`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Used by `next`, `prev`, ranges algorithms, and iterator adaptors that need standardized iterator movement.

## Risks
Negative distances are only valid for bidirectional iterators; losing the pedantic assertions or concept branches can create undefined movement. Sized-sentinel arithmetic must preserve sign semantics.

## Test/Build Signals
Cover input, bidirectional, random-access, sized sentinel, assignable sentinel, bounded range, negative distance diagnostics/assertions, constexpr use, and C++20 CPO overload resolution.
