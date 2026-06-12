# Research: sources/llvm-project/libc/src/__support/CPP/utility/move.h

## Purpose
Implements libc's `cpp::move` cast.

## Important APIs/Data Structures
`move(T&&)` returns `remove_reference_t<T>&&` via `static_cast`.

## Control Flow
Template deduction captures the input category and unconditionally casts to an xvalue of the underlying type.

## Dependencies
Depends on nearby libc CPP utility/type-trait headers and macro configuration; downstream users include it through `src/__support/CPP/utility.h` or individual utility headers. Direct include/build references observed here: #include "src/__support/CPP/type_traits/remove_reference.h", #include "src/__support/macros/attributes.h" // LIBC_INLINE, #include "src/__support/macros/config.h"

## Integration Points
Integrated by libc support containers and templates that need move/forward/in-place/index-sequence primitives without depending on `<utility>`.

## Risks
Risk is value-category or SFINAE misuse: evaluated `declval`, incorrect `forward` template arguments, or recursive integer-sequence depth can produce hard compile failures.

## Test/Build Signals
Build signals are compile-only and constexpr tests for utility behavior, especially perfect-forwarding overloads and sequence shape. Failures appear as template substitution or static assertion errors. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
