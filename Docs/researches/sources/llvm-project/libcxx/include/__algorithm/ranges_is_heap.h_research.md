# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_is_heap.h

## Purpose
Provides `std::ranges::is_heap`, checking whether a range satisfies heap ordering.

## Important APIs/Data Structures
Public surface is `ranges::is_heap`. Implementation object/type: `__is_heap`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
combines comparator/predicate with projection via `__make_projected` helpers; key internal calls: `__make_projected`, `__is_heap_until`, `next`.

## Dependencies
algorithm helpers `__algorithm/is_heap_until.h`, `__algorithm/make_projected.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__iterator/next.h`, `__iterator/projected.h`; functional/projection support `__functional/identity.h`, `__functional/ranges_operations.h`; support headers `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Projection and comparator forwarding must avoid extra copies and preserve predicate semantics.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, projection and custom predicate/comparator coverage, random-access iterator coverage, plus representative libc++ conformance tests for the named algorithm.
