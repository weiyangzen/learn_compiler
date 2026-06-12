# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_shift_right.h

## Purpose
Provides C++23 `std::ranges::shift_right`, shifting elements toward the end and returning the valid subrange.

## Important APIs/Data Structures
Public surface is `ranges::shift_right`. Implementation object/type: `__fn`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
uses sized-sentinel/range fast paths or early exits when available; delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__shift_right`, `distance`, `advance`.

## Dependencies
algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/shift_right.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/subrange.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/distance.h`, `__iterator/incrementable_traits.h`, `__iterator/permutable.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++23 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Availability is gated to C++23, so includes and tests must account for feature-version boundaries.

## Test/Build Signals
Build signal is successful inclusion under C++23 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, sized and unsized sentinel paths, plus representative libc++ conformance tests for the named algorithm.
