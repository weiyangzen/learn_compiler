# Research: sources/llvm-project/libc/src/__support/CPP/utility/declval.h

## Purpose
Provides an unevaluated-context value producer for template metaprogramming.

## Important APIs/Data Structures
`declval<T>()` returns `add_rvalue_reference_t<T>` and contains a static assertion through `always_false` to prevent evaluated use.

## Control Flow
Only valid in unevaluated contexts; if code tries to execute it, compilation trips the assertion.

## Dependencies
Depends on nearby libc CPP utility/type-trait headers and macro configuration; downstream users include it through `src/__support/CPP/utility.h` or individual utility headers. Direct include/build references observed here: #include "src/__support/CPP/type_traits/add_rvalue_reference.h", #include "src/__support/CPP/type_traits/always_false.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by libc support containers and templates that need move/forward/in-place/index-sequence primitives without depending on `<utility>`.

## Risks
Risk is value-category or SFINAE misuse: evaluated `declval`, incorrect `forward` template arguments, or recursive integer-sequence depth can produce hard compile failures.

## Test/Build Signals
Build signals are compile-only and constexpr tests for utility behavior, especially perfect-forwarding overloads and sequence shape. Failures appear as template substitution or static assertion errors. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
