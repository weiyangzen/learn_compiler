# Research: sources/llvm-project/libc/src/__support/CPP/utility.h

## Purpose
Umbrella header for libc's small utility primitives.

## Important APIs/Data Structures
Includes `declval`, `forward`, `in_place`, `integer_sequence`, and `move` utility headers.

## Control Flow
No declarations of its own; control flow is include aggregation through header guards.

## Dependencies
Depends on nearby libc CPP utility/type-trait headers and macro configuration; downstream users include it through `src/__support/CPP/utility.h` or individual utility headers. Direct include/build references observed here: #include "src/__support/CPP/utility/declval.h", #include "src/__support/CPP/utility/forward.h", #include "src/__support/CPP/utility/in_place.h", #include "src/__support/CPP/utility/integer_sequence.h", #include "src/__support/CPP/utility/move.h"

## Integration Points
Integrated by libc support containers and templates that need move/forward/in-place/index-sequence primitives without depending on `<utility>`.

## Risks
Risk is value-category or SFINAE misuse: evaluated `declval`, incorrect `forward` template arguments, or recursive integer-sequence depth can produce hard compile failures.

## Test/Build Signals
Build signals are compile-only and constexpr tests for utility behavior, especially perfect-forwarding overloads and sequence shape. Failures appear as template substitution or static assertion errors. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
