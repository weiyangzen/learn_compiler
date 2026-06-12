# Research: sources/llvm-project/libc/test/src/math/ILogbTest.h

## Purpose
Provides shared tests for ilogb-family exponent extraction returning int.

## Important APIs/Data Structures
LlvmLibcILogbTest, ILogbFunc<T>::Func, FPBits, ManipulationFunctions, LIST_ILOGB_TESTS-style consumer methods if present, and FP_ILOGB0/FP_ILOGBNAN expectations.

## Control Flow
Checks zero/NaN/infinity sentinel returns, powers of two, selected integers, then samples subnormal and normal ranges and compares against FPUtil exponent calculations.

## Dependencies
Depends on math_macros, CPP limits INT_MAX, FPBits, ManipulationFunctions, FEnvSafeTest, and UnitTest.

## Integration Points
Used by ilogb variant tests in the math suite to bind concrete floating types.

## Risks
Subnormal and normal sampling depend on exponent helper semantics. The file checks INT_MAX for infinities rather than FE_INVALID behavior.

## Test/Build Signals
Signals are passing special-number, powers-of-two, integer, subnormal, and normal range tests in consumers.
