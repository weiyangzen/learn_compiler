# Research: sources/llvm-project/libc/test/src/wchar/wcstof_test.cpp

## Purpose
Validates `wcstof` wide-string to float conversion against exact IEEE-754 bit patterns, end-pointer lengths, errno behavior, decimal/hex paths, rounding, subnormals, infinities, and NaN payload syntax.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcstof`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
A helper converts expected raw bits into `FPBits<float>`, calls `wcstof`, verifies exact floating output, checks errno, and verifies consumed length through `str_end`. The declared test cases are `BasicDecimalTests`, `DecimalOutOfRangeTests`, `DecimalsWithRoundingProblems`, `DecimalSubnormals`, `DecimalWithLongExponent`, `BasicHexadecimalTests`, `HexadecimalSubnormalTests`, `HexadecimalSubnormalRoundingTests`, `HexadecimalNormalRoundingTests`, `HexadecimalsWithRoundingProblems`, `HexadecimalOutOfRangeTests`, `InfTests`, `SimpleNaNTests`, `NaNWithParenthesesEmptyTest`, `NaNWithParenthesesValidNumberTests`, `NaNWithParenthesesInvalidSequenceTests`, `NaNWithParenthesesValidSequenceInvalidNumberTests`.

## Dependencies
`"src/wchar/wcstof.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/FPMatcher.h"`, `"test/UnitTest/RoundingModeUtils.h"`, `"test/UnitTest/Test.h"`.

## Integration Points
Sits in the wchar numeric-conversion tests and shares floating-point matcher and rounding-mode infrastructure with libc conversion tests.

## Risks
Exact raw-bit expectations make this sensitive to rounding-mode setup, NaN payload handling, and IEEE-754 assumptions.

## Test/Build Signals
Test signal is 17 LLVM libc unit-test cases: `LlvmLibcWcstofTest.BasicDecimalTests`, `LlvmLibcWcstofTest.DecimalOutOfRangeTests`, `LlvmLibcWcstofTest.DecimalsWithRoundingProblems`, `LlvmLibcWcstofTest.DecimalSubnormals`, `LlvmLibcWcstofTest.DecimalWithLongExponent`, `LlvmLibcWcstofTest.BasicHexadecimalTests`, `LlvmLibcWcstofTest.HexadecimalSubnormalTests`, `LlvmLibcWcstofTest.HexadecimalSubnormalRoundingTests`, `LlvmLibcWcstofTest.HexadecimalNormalRoundingTests`, `LlvmLibcWcstofTest.HexadecimalsWithRoundingProblems`, `LlvmLibcWcstofTest.HexadecimalOutOfRangeTests`, `LlvmLibcWcstofTest.InfTests`, .... Errno assertions are part of the pass/fail contract. The test fixture forces nearest rounding mode before floating-point conversion checks.
