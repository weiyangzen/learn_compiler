# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_is_permutation.h

## Purpose
Provides `std::ranges::is_permutation`, testing whether two ranges contain the same projected multiset under a predicate.

## Important APIs/Data Structures
Public surface is `ranges::is_permutation`. Implementation object/type: `__is_permutation`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
uses sized-sentinel/range fast paths or early exits when available; delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; key internal calls: `__is_permutation`, `distance`.

## Dependencies
algorithm helpers `__algorithm/is_permutation.h`, `__algorithm/iterator_operations.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/distance.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, sized and unsized sentinel paths, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
