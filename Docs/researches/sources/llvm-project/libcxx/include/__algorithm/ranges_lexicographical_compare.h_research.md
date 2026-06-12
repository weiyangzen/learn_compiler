# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_lexicographical_compare.h

## Purpose
Provides `std::ranges::lexicographical_compare` for projected lexicographical ordering of two ranges.

## Important APIs/Data Structures
Public surface is `ranges::lexicographical_compare`. Implementation object/type: `__lexicographical_compare`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
unwraps ranges before delegating, then rewraps returned iterators where needed; key internal calls: `__unwrap_range`, `__lexicographical_compare`.

## Dependencies
algorithm helpers `__algorithm/lexicographical_compare.h`, `__algorithm/unwrap_range.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/invoke.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Unwrap/rewrap paths must preserve iterator identity for debug, contiguous, and wrapped iterator modes. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
