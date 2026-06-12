# Research: sources/llvm-project/libc/test/src/__support/FPUtil/fpbits_test.cpp

## Purpose
This file is the broad unit-test coverage for `FPRep` and `FPBits`, libc's bit-level floating-point representations. It validates exact encodings, classification predicates, next-representable-value helpers, and string formatting for binary16, binary32, binary64, binary128, x86 binary80, `long double`, and optional `float128`.

## Important APIs/Data Structures
Important types include `FPRep<FPType::...>`, `FPBits<T>`, `Sign`, `UInt<N>`, user-defined integer literals, and `FPType`. Local enums model representative floating categories: zero, min/max subnormal, min/max normal, one, infinity, signaling NaN, and quiet NaN. The helper `make<T>(Sign, FP)` constructs all representative values for typed tests.

## Control Flow
The file begins with exact bit-pattern assertions for each FP representation. Conditional x86 binary80 tests cover 12-byte and 16-byte `long double` layouts and special x87 NaN classifications. Typed tests iterate all signs and representative categories to check predicates such as `is_zero`, `is_inf`, `is_nan`, `is_normal`, and `is_subnormal`, then test `next_toward_inf`. Later tests construct `FPBits` from native values and assert sign, biased exponent, mantissa, raw integer representation, and formatted output strings.

## Dependencies
It depends on `FPBits.h`, `fpbits_str.h`, `big_int.h`, integer literal helpers, target type property macros, `sign.h`, and the unit test framework. Conditional compilation depends heavily on target floating-point layout macros such as `LIBC_TYPES_LONG_DOUBLE_IS_X86_FLOAT80`, `LIBC_TYPES_HAS_FLOAT128`, and native `__SIZEOF_LONG_DOUBLE__`.

## Integration Points
`FPBits` and `FPRep` are foundational for libc math, conversion, formatting, and special-value handling. This test anchors the exact constants used by higher-level FP utility tests, including bfloat16, dyadic float, comparison, and rounding code.

## Risks
The file is tightly coupled to platform floating layouts and string formatting, so intentional representation or formatting changes require coordinated test updates. X86 binary80 handling has many unusual encodings and can expose ABI-specific differences. The tests cover representative values rather than every possible payload or mantissa.

## Test/Build Signals
Passing is a strong signal that libc's floating-point bit model matches the target ABI. Compilation of optional sections confirms feature detection for x87 `long double`, `float16`, and `float128`.
