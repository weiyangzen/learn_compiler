# Research: sources/llvm-project/libc/test/src/wchar/wcstod_test.cpp

## Purpose
Validates `wcstod` wide-string to double conversion against exact IEEE-754 bit patterns, end-pointer lengths, errno behavior, decimal/hex paths, overflow/underflow, fallback cases, and fuzz regressions.

## Important APIs/Data Structures
Primary libc calls under test or setup: `wcstod`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
A helper converts expected raw bits into `FPBits<double>`, calls `wcstod`, checks success or `ERANGE`, and verifies the consumed character count through `str_end`. The declared test cases are `SimpleTest`, `SpecificFailures`, `FuzzFailures`.

## Dependencies
`"src/wchar/wcstod.h"`, `"src/__support/FPUtil/FPBits.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/RoundingModeUtils.h"`, `"test/UnitTest/Test.h"`, `<stddef.h>`.

## Integration Points
Sits in the wchar numeric-conversion tests and shares floating-point matcher and rounding-mode infrastructure with libc conversion tests.

## Risks
Exact raw-bit expectations make this sensitive to rounding-mode setup, parser fallback behavior, and IEEE-754 assumptions.

## Test/Build Signals
Test signal is 3 LLVM libc unit-test cases: `LlvmLibcWcstodTest.SimpleTest`, `LlvmLibcWcstodTest.SpecificFailures`, `LlvmLibcWcstodTest.FuzzFailures`. Errno assertions are part of the pass/fail contract. The test fixture forces nearest rounding mode before floating-point conversion checks.
