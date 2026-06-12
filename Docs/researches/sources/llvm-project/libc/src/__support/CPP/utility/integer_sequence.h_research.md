# Research: sources/llvm-project/libc/src/__support/CPP/utility/integer_sequence.h

## Purpose
Provides integer and index sequence generation for variadic template expansion.

## Important APIs/Data Structures
`integer_sequence<T, Ints...>` stores `value_type`, `size()`, and `append`; `make_integer_sequence<T, N>` recursively builds sequences; aliases define `index_sequence` and `make_index_sequence`.

## Control Flow
Recursive template inheritance appends `N-1` until the `N=-1` base case returns an empty sequence.

## Dependencies
Depends on nearby libc CPP utility/type-trait headers and macro configuration; downstream users include it through `src/__support/CPP/utility.h` or individual utility headers. Direct include/build references observed here: #include "src/__support/CPP/type_traits/is_integral.h", #include "src/__support/macros/config.h", #include <stddef.h>

## Integration Points
Integrated by libc support containers and templates that need move/forward/in-place/index-sequence primitives without depending on `<utility>`.

## Risks
Risk is value-category or SFINAE misuse: evaluated `declval`, incorrect `forward` template arguments, or recursive integer-sequence depth can produce hard compile failures.

## Test/Build Signals
Build signals are compile-only and constexpr tests for utility behavior, especially perfect-forwarding overloads and sequence shape. Failures appear as template substitution or static assertion errors. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
