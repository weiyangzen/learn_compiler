# Research: sources/llvm-project/libc/src/__support/CPP/utility/forward.h

## Purpose
Implements perfect-forwarding casts.

## Important APIs/Data Structures
Two overloads of `forward<T>` accept `remove_reference_t<T>&` and `remove_reference_t<T>&&`; the rvalue overload asserts `T` is not an lvalue reference.

## Control Flow
Overload resolution selects lvalue or rvalue input, then `static_cast<T&&>` preserves the intended value category.

## Dependencies
Depends on nearby libc CPP utility/type-trait headers and macro configuration; downstream users include it through `src/__support/CPP/utility.h` or individual utility headers. Direct include/build references observed here: #include "src/__support/CPP/type_traits/is_lvalue_reference.h", #include "src/__support/CPP/type_traits/remove_reference.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by libc support containers and templates that need move/forward/in-place/index-sequence primitives without depending on `<utility>`.

## Risks
Risk is value-category or SFINAE misuse: evaluated `declval`, incorrect `forward` template arguments, or recursive integer-sequence depth can produce hard compile failures.

## Test/Build Signals
Build signals are compile-only and constexpr tests for utility behavior, especially perfect-forwarding overloads and sequence shape. Failures appear as template substitution or static assertion errors. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
