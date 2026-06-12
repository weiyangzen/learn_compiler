# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_partition_copy.h

## Purpose
Provides `std::ranges::partition_copy`, copying elements into separate true and false output ranges.

## Important APIs/Data Structures
Public surface is `ranges::partition_copy`. Implementation object/type: `__partition_copy`. Aliases/results: `partition_copy_result`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms. Important standard result shapes: `partition_copy_result = in_out_out_result`.

## Control Flow
range overloads use borrowed iterator/subrange aliases to model dangling correctly.

## Dependencies
algorithm helpers `__algorithm/in_out_out_result.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/invoke.h`; support headers `__type_traits/remove_cvref.h`, `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
