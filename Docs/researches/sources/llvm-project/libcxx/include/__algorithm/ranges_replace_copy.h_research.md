# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_replace_copy.h

## Purpose
Provides `std::ranges::replace_copy`, copying a range while substituting matching values.

## Important APIs/Data Structures
Public surface is `ranges::replace_copy`. Implementation object/type: `__replace_copy`. Aliases/results: `replace_copy_result`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms. Important standard result shapes: `replace_copy_result = in_out_result`.

## Control Flow
range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__replace_copy_if_impl`.

## Dependencies
algorithm helpers `__algorithm/ranges_replace_copy_if.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/invoke.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
