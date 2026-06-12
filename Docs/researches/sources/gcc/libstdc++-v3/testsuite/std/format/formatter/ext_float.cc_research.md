# Research: sources/gcc/libstdc++-v3/testsuite/std/format/formatter/ext_float.cc

## Purpose
Checks optional formatting support for extended floating-point types when the target and libstdc++ expose formatters for them.

## Important APIs/Data Structures
The central helper is `format_float<T>()`, which uses `std::format` and expects a fixed rendering; the file also uses either `std::formattable` or `std::semiregular<std::formatter<T, char>>` as a compatibility concept depending on language mode.

## Control Flow
Separate `test_*` helpers gate on target macros such as `__FLT16_DIG__` or `__SIZEOF_FLOAT128__`, then either `VERIFY(format_float<T>())` or print a fallback message when the type is not formattable; `main` runs all helpers.

## Dependencies
It depends on `<format>`, `testsuite_hooks.h`, and multiple target macros for the optional extended types.

## Integration Points
This is a portability-oriented runtime test for libstdc++'s formatter coverage beyond the core `float`/`double` set.

## Risks
The executed branch set is highly target-dependent, so missing hardware or type support can leave large portions untested in some environments.

## Test/Build Signals
The `dg-do run` directive plus the branch-local `VERIFY` calls are the main signals; absence of support prints text but is not considered failure.
