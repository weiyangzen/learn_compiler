# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_equal.h

## Purpose
Provides the C++20 `std::ranges::equal` customization point for comparing two iterator/sentinel pairs or two ranges with optional predicate and projections.

## Important APIs/Data Structures
Public surface is `ranges::equal`. Implementation object/type: `__equal`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
uses sized-sentinel/range fast paths or early exits when available; unwraps ranges before delegating, then rewraps returned iterators where needed; key internal calls: `__unwrap_range`, `__equal_impl`.

## Dependencies
algorithm helpers `__algorithm/equal.h`, `__algorithm/unwrap_range.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/size.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/indirectly_comparable.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Unwrap/rewrap paths must preserve iterator identity for debug, contiguous, and wrapped iterator modes. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, sized and unsized sentinel paths, projection and custom predicate/comparator coverage, plus representative libc++ conformance tests for the named algorithm.
