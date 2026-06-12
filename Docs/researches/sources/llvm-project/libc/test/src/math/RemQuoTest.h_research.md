# Research: sources/llvm-project/libc/test/src/math/RemQuoTest.h

## Purpose
Provides shared tests for remquo-family remainder and quotient-bit behavior.

## Important APIs/Data Structures
RemQuoTestTemplate<T>, RemQuoFunc, FPBits bounds, mpfr::BinaryInput, mpfr::RemQuoResult, and LIST_REMQUO_TESTS.

## Control Flow
Checks special NaN/domain cases and quotient output, equal numerator/denominator sign behavior, then compares sampled subnormal and normal inputs against MPFR RemQuo.

## Dependencies
Depends on math_macros, FPUtil BasicOperations/FPBits, FEnvSafeTest, FPMatcher, UnitTest, and MPFRUtils.

## Integration Points
Used by remquo variant tests in the math suite.

## Risks
Quotient sign and zero sign are bit-sensitive. Some normal samples can yield NaN and are handled specially before MPFR comparison.

## Test/Build Signals
Signals are SpecialNumbers, EqualNumeratorAndDenominator, SubnormalRange, and NormalRange passing.
