# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_find_last.h

## Purpose
Provides C++23 `std::ranges::find_last`, `find_last_if`, and `find_last_if_not`, each returning the last matching element as a subrange.

## Important APIs/Data Structures
Public surface is `ranges::find_last, ranges::find_last_if, ranges::find_last_if_not`. Implementation object/type: `__find_last`, `__op`, `__find_last_if`, `__find_last_if_not`. Provides 9 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `next`, `prev`, `__find_last_impl`.

## Dependencies
range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/subrange.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/indirectly_comparable.h`, `__iterator/next.h`, `__iterator/prev.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/invoke.h`, `__functional/ranges_operations.h`; support headers `__utility/forward.h`, `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++23 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics. Availability is gated to C++23, so includes and tests must account for feature-version boundaries.

## Test/Build Signals
Build signal is successful inclusion under C++23 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, projection and custom predicate/comparator coverage, bidirectional iterator coverage, plus representative libc++ conformance tests for the named algorithm.
