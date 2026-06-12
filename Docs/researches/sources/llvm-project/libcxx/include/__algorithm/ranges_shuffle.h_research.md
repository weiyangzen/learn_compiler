# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_shuffle.h

## Purpose
Provides `std::ranges::shuffle`, randomly permuting a random-access range using a uniform random bit generator.

## Important APIs/Data Structures
Public surface is `ranges::shuffle`. Implementation object/type: `__shuffle`. Provides 2 constrained call/operator overload(s), typically iterator/sentinel and range forms.

## Control Flow
delegates through `_RangeAlgPolicy` so shared classic algorithm machinery uses ranges iterator operations; range overloads use borrowed iterator/subrange aliases to model dangling correctly; key internal calls: `__shuffle`.

## Dependencies
algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/shuffle.h`, `__algorithm/uniform_random_bit_generator_adaptor.h`; range access/concept utilities `__ranges/access.h`, `__ranges/concepts.h`, `__ranges/dangling.h`; iterator concepts/traits `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__iterator/next.h`, `__iterator/permutable.h`; functional/projection support `__functional/invoke.h`, `__functional/ranges_operations.h`; support headers `__random/uniform_random_bit_generator.h`, `__type_traits/remove_reference.h`, `__utility/forward.h`, `__utility/move.h`.

## Integration Points
Integrated into libc++ ranges `<algorithm>` as a C++20 niebloid/CPO in `namespace std::ranges`. Iterator/sentinel overloads support direct calls, while range overloads connect to `ranges::begin/end` and borrowed-range return machinery.

## Risks
Concept constraints must stay aligned with the C++ standard; small signature changes can affect overload resolution and diagnostics. Borrowed-range return types are important to avoid returning usable iterators into temporaries.

## Test/Build Signals
Build signal is successful inclusion under C++20 mode with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover constexpr evaluation, borrowed/dangling range cases, random-access iterator coverage, plus representative libc++ conformance tests for the named algorithm.
