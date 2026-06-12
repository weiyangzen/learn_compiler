# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_is_sorted.h

## Purpose
Provides `std::ranges::is_sorted`, checking sorted order through `is_sorted_until`.

## Important APIs/Data Structures
Public surface is `ranges::is_sorted`. Implementation object/type: `__is_sorted`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
key internal calls: `__is_sorted_until_impl`.

## Dependencies
algorithm helpers `__algorithm/ranges_is_sorted_until.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
