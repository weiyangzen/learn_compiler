# Research: sources/llvm-project/libcxx/include/__debug_utils/randomize_range.h

## Purpose
This internal debug utility optionally randomizes algorithm output ranges to expose code that relies on unspecified ordering stability.

## Important APIs/Data Structures
It defines `std::__debug_randomize_range<_AlgPolicy>(_Iterator, _Sentinel)`. When `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY` is enabled, the function calls `std::__shuffle` with `__libcpp_debug_randomizer()`.

## Control Flow
The function is always available, but its body is conditional. In randomization builds it rejects C++03, skips work during constant evaluation, and shuffles the range at runtime. Otherwise it casts parameters to void.

## Dependencies
Base dependency is `<__config>`. The randomized path depends on `<__algorithm/shuffle.h>` and `<__type_traits/is_constant_evaluated.h>`.

## Integration Points
Sorting and other algorithms can call this after producing ranges whose relative order is unspecified, allowing debug builds to shake out hidden stability assumptions.

## Risks
Randomization changes observable order in debug-only configurations, so tests that assume unspecified order may become flaky by design. The feature is unavailable for C++03.

## Test/Build Signals
Build with and without `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY`; confirm no runtime shuffle in constant evaluation and compile failure for C++03 randomization mode.
