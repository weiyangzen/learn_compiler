# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_stable_partition.h

## Purpose
Provides `std::ranges::stable_partition`, partitioning while preserving relative order.

## Important APIs/Data Structures
Public surface is `ranges::stable_partition`. Implementation object/type: `__stable_partition`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
combines comparator/predicate with projection via `__make_projected` helpers; delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__make_projected`, `__stable_partition`, `next`.

## Dependencies
algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/make_projected.h`, `__algorithm/ranges_iterator_concept.h`, `__algorithm/stable_partition.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`, `__ranges/subrange.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__iterator/next.h`, `__iterator/permutable.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/invoke.h`, `__functional/ranges_operations.h`; support headers `__type_traits/remove_cvref.h`, `__utility/forward.h`, `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, projection and custom predicate/comparator coverage, bidirectional iterator coverage, plus representative libc++ conformance tests for the named algorithm.
