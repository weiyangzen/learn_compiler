# Research: sources/llvm-project/libc/test/src/__support/str_to_float_test.cpp

## Purpose
Specializes the string-to-floating internal tests for `float`, emphasizing 32-bit fast-path limits, fallback detection, and smallest-subnormal rounding behavior.

## Important APIs/Data Structures
Uses `LlvmLibcStrToFloatTest<float>` from `str_to_fp_test.h` to call `internal::clinger_fast_path<float>`, `internal::eisel_lemire<float>`, and `internal::simple_decimal_conversion<float>`.

## Control Flow
Tests call fixture helpers with decimal mantissa/exponent pairs and expected raw mantissa/exponent fields. Specific cases cover Clinger fast path success/failure, an Eisel-Lemire midpoint fallback, smallest positive subnormal parsing, underflow to zero, and a direct extra-type conversion check.

## Dependencies
Depends on libc macro config and the shared `str_to_fp_test.h` fixture, which pulls in FP bits and conversion internals.

## Integration Points
Protects `strtof`-facing internals at a lower level than public stdlib tests.

## Risks
The sensitive cases are 24-bit mantissa rounding, underflow ERANGE behavior, and selecting fallback when the fast algorithm cannot decide.

## Test/Build Signals
Runtime success is exact raw mantissa/exponent equality and expected error codes for underflow cases.
