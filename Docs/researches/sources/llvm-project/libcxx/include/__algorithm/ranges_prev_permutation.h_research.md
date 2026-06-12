# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_prev_permutation.h

## Purpose
Provides `std::ranges::prev_permutation`, permuting a bidirectional range to the previous lexicographic ordering.

## Important APIs/Data Structures
Public surface is `ranges::prev_permutation`. Implementation object/type: `__prev_permutation`. Aliases/results: `prev_permutation_result`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms. Important standard result shapes: `prev_permutation_result = in_found_result`.

## Control Flow
combines comparator/predicate with projection via `__make_projected` helpers; delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__prev_permutation`, `__make_projected`.

## Dependencies
algorithm helpers `__algorithm/in_found_result.h`, `__algorithm/iterator_operations.h`, `__algorithm/make_projected.h`, `__algorithm/prev_permutation.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/sortable.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`, `__utility/pair.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, projection and custom predicate/comparator coverage, bidirectional iterator coverage, plus representative libc++ conformance tests for the named algorithm.
