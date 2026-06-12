# Research: sources/llvm-project/libc/test/src/__support/str_to_double_test.cpp

## Purpose
Specializes the shared string-to-floating test fixture for `double`, checking fast paths, fallback boundaries, exact mantissa/exponent output, subnormal handling, and ERANGE reporting.

## Important APIs/Data Structures
Uses `LlvmLibcStrToFloatTest<double>` from `str_to_fp_test.h`, which wraps `internal::clinger_fast_path<double>`, `internal::eisel_lemire<double>`, and `internal::simple_decimal_conversion<double>`.

## Control Flow
Fixture helper calls feed decimal mantissa/exponent pairs or decimal strings into conversion internals, then compare raw mantissa and binary exponent fields. Tests cover simple values, extended positive/negative exponents, historical Eisel-Lemire failures, fallback states, decimals, huge exponents, and subnormals.

## Dependencies
Depends on `str_to_fp_test.h`, libc macro config, and indirectly on `str_to_float.h`, FP bits, and `uint128`.

## Integration Points
Directly protects libc `strtod` conversion internals before public stdlib wrappers consume them.

## Risks
Key risks are rounding at half-way cases, incorrect fallback detection, subnormal boundary transitions, and missing ERANGE on underflow.

## Test/Build Signals
Success is exact equality of encoded mantissa/exponent values and expected error code, not approximate floating comparison.
