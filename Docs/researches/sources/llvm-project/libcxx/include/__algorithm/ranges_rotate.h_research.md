# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_rotate.h

## Purpose
Provides `std::ranges::rotate`, rotating a permutable range around a middle iterator.

## Important APIs/Data Structures
Public surface is `ranges::rotate`. Implementation object/type: `__rotate`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms. Important standard result shapes: `rotate returns subrange`.

## Control Flow
delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__rotate`.

## Dependencies
algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/ranges_iterator_concept.h`, `__algorithm/rotate.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/subrange.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__iterator/permutable.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, plus representative libc++ conformance tests for the named algorithm.
