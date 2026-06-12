# Research: sources/gcc/libstdc++-v3/src/c++11/snprintf_lite.cc

## Purpose
This file implements a minimal internal formatting routine used for exception message construction, especially in contexts where the full `snprintf` machinery is unnecessary or undesirable.

## Important APIs/Data Structures
The exported helpers are `__throw_insufficient_space`, `__concat_size_t`, and `__snprintf_lite`. Supported format directives are deliberately restricted to `%%`, `%s`, and `%zu`.

## Control Flow
`__snprintf_lite` scans the format string one character at a time, copying literals into the destination and expanding only the supported directives. If any expansion would exceed the buffer limit it calls `__throw_insufficient_space`, which constructs a prefixed diagnostic message on the stack and throws `logic_error`; `%zu` formatting is delegated to `__concat_size_t`, which builds decimal digits in reverse then copies them forward.

## Dependencies
The file includes `<stdarg.h>`, `<stddef.h>`, and `<bits/stdexcept_throw.h>`, and uses `__builtin_alloca` plus raw builtin memory operations. It lives in `__gnu_cxx` and is referenced by `functexcept.cc`.

## Integration Points
Its main visible consumer in this subset is `__throw_out_of_range_fmt`, which uses it to build detailed range-check messages. The narrow supported format set reflects that tightly scoped integration.

## Risks
The function intentionally understands only a subset of format strings; accidental reuse with unsupported directives would silently print stray `%` text or throw if the output overruns the buffer. Because buffer exhaustion is treated as a logic error, callers assume their sizing heuristics are correct.

## Test/Build Signals
Validation should cover each supported directive, mixed-format strings, exact-boundary buffer sizes, and the insufficient-space throw path. Since the routine underpins exception text, regression tests should also confirm NUL termination.
