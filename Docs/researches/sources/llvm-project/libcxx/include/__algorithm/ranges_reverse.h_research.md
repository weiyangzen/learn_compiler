# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_reverse.h

## Purpose
Provides `std::ranges::reverse`, reversing a bidirectional permutable range in place.

## Important APIs/Data Structures
Public surface is `ranges::reverse`. Implementation object/type: `__reverse`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `next`, `iter_swap`.

## Dependencies
range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iter_swap.h`, `__iterator/next.h`, `__iterator/permutable.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, random-access iterator coverage, bidirectional iterator coverage, plus representative libc++ conformance tests for the named algorithm.
