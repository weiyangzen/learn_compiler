# Research: sources/llvm-project/libc/test/src/stdlib/strtold_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/strtold_test.cpp` tests LLVM libc's `strtold` across the supported long-double storage formats.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::strtold(const char *, char **) -> long double`. `LlvmLibcStrToLDTest::run_test` compares `FPBits<long double>` sign, exponent, mantissa, raw storage, end-pointer offset, and errno. `SELECT_CONST` chooses expectations for float64, x86 float80, or float128 long double.

## Control Flow
Tests cover ordinary decimal and hexadecimal inputs, Eisel-Lemire fallback cases, historical double and float80 failures, maximum finite values, overflow, subnormal and small normal boundaries, complex hexadecimal numbers, infinities, and NaN payload parsing.

## Dependencies
Dependencies are `FPUtil/FPBits`, `uint128`, `src/stdlib/strtold.h`, `ErrnoCheckingTest`, `Test.h`, and `<stddef.h>`. CMake links errno, uint128 support, and `libc.src.stdlib.strtold`.

## Integration Points
It integrates `strtold` with architecture-dependent long-double representation support and documents exact expected encodings for each configured format.

## Risks
Risks are high because expectations differ by long-double ABI. Changes to long-double representation macros, parser rounding, or NaN payload policy can affect many assertions at once.

## Test/Build Signals
Build signal: exactly one supported long-double macro selects the proper expectations and the target compiles. Test signal: raw storage fields, end offsets, and errno match the selected ABI's matrix.
