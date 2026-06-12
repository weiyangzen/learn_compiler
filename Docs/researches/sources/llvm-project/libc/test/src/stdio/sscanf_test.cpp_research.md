# Research: sources/llvm-project/libc/test/src/stdio/sscanf_test.cpp

## Purpose
This file tests the public string-backed scanner `LIBC_NAMESPACE::sscanf`. It covers string, integer, floating-point, current-position, pointer, and combined conversions.

## Important APIs/data structures
The primary API is `sscanf(const char *, const char *, ...)`. The tests use output variables of several scalar types, fixed character buffers, `void *` pointer destinations, `LIBC_NAMESPACE::cpp::numeric_limits`, and floating-point matchers from `test/UnitTest/FPMatcher.h`. `FPBits` supplies infinity and NaN values.

## Control flow
The tests feed literal input strings into `sscanf` and assert both assignment counts and destination values. Integer sections cover `%d`, `%i`, `%x`, `%o`, `%u`, base selection, max widths, assignment suppression, overflow, and length modifiers. Floating sections cover decimal, hexadecimal, exponent forms, infinities, NaNs, long inputs, invalid partial forms, max width, and assignment suppression. Later sections check `%n`, pointer parsing through `%p`, and mixed conversions with failure boundaries.

## Dependencies
The file includes `src/stdio/sscanf.h`, EOF macros, LLVM libc numeric limits, floating-point bits, FP matchers, and the unit test framework.

## Integration points
This is the public API integration test for the scanf parser, converter, string reader, integer conversion, and floating conversion subsystems. It verifies that assignment counts and output side effects align with standard scanf behavior.

## Risks
Floating-point parsing is highly sensitive to rounding, long input strings, platform long-double behavior, and special-value spelling. Some overflow behavior is implementation-defined or chosen for compatibility and may not map directly to all external libc expectations.

## Test/build signals
The file defines many `LlvmLibcSScanfTest` cases. Passing provides broad signal that string-backed scanning behaves correctly across numeric, textual, pointer, and mixed-conversion paths.
