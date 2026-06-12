# Research: sources/gcc/libstdc++-v3/include/debug/macros.h

## Purpose
This header defines the concrete verification macros used by libstdc++ debug wrappers. It is where check failures are turned into `_Error_formatter` diagnostics with exact file, line, and function context.

## Important APIs/Data Structures
The top-level verification entry points are `_GLIBCXX_DEBUG_VERIFY_AT_F`, `_GLIBCXX_DEBUG_VERIFY_AT`, and `_GLIBCXX_DEBUG_VERIFY`. On top of those, the file defines many domain-specific checks: range validation, insert/erase preconditions, subscript bounds, bucket bounds, non-emptiness, sortedness, partitioning, heap structure, load-factor positivity, and allocator equality.

## Control Flow
Every macro ultimately evaluates a condition and, on failure, constructs a formatter via `__gnu_debug::_Error_formatter::_S_at(...)`, attaches typed parameters with the fluent `_M_message(...)._M_iterator(...)._M_sequence(...)` style, and calls `_M_error()`. The higher-level macros often sequence several checks, for example validating range shape before checking self-insertion or verifying iterator attachment before erase.

## Dependencies
This header depends on `_Error_formatter` from `debug/formatter.h` and helper functions from `debug/functions.h` and `debug/helper_functions.h`. It also expects safe-iterator/safe-sequence operations such as `_M_singular`, `_M_attached_to`, `_M_before_dereferenceable`, and `_M_can_compare`.

## Integration Points
`debug/debug.h` maps the generic `__glibcxx_requires_*` interface onto these macros in debug hosted builds. Container and algorithm debug wrappers call these macros directly to enforce preconditions and invariants.

## Risks
These are macros, so arguments can be evaluated multiple times unless callers are careful. That tradeoff is intentional because file and line fidelity matter for diagnostics. The macros are also tightly coupled to safe-iterator internals, which makes refactoring difficult and raises the cost of invariant changes.

## Test/Build Signals
Useful tests intentionally trigger each major macro family and assert that the right diagnostic category and call-site information are produced. Because these checks are macro-based, preprocessing and compilation tests are as important as runtime failure tests.
