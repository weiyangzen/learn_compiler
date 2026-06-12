# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_search_n.h

## Purpose
Provides `std::ranges::search_n`, finding a run of count projected elements equal to a value.

## Important APIs/Data Structures
Public surface is `ranges::search_n`. Implementation object/type: `__search_n`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
uses sized-sentinel/range fast paths or early exits when available; delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__search_n_random_access_impl`, `__search_n_forward_impl`, `distance`, `advance`.

## Dependencies
algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/search_n.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/size.h`, `__ranges/subrange.h`; iterator concepts/traits `__iterator/advance.h`, `__iterator/concepts.h`, `__iterator/distance.h`, `__iterator/incrementable_traits.h`, `__iterator/indirectly_comparable.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`, `__utility/pair.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, sized and unsized sentinel paths, projection and custom predicate/comparator coverage, random-access iterator coverage, plus representative libc++ conformance tests for the named algorithm.
