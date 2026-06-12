# Research: sources/llvm-project/libc/test/include/complex_test.cpp

## Purpose
Checks complex-number macro exposure and constructors, including `I`, `_Complex_I`, and `CMPLX`-style behavior.

## Important APIs and Data Structures
UnitTest cases `LlvmLibcComplexTest.VersionMacro`, `LlvmLibcComplexTest.IMacro`, `LlvmLibcComplexTest._Complex_IMacro`, `LlvmLibcComplexTest.CMPLXMacro`.

## Control Flow
The UnitTest runner discovers `LlvmLibcComplexTest.VersionMacro`, `LlvmLibcComplexTest.IMacro`, `LlvmLibcComplexTest._Complex_IMacro`, `LlvmLibcComplexTest.CMPLXMacro`; the test bodies use `EXPECT_EQ`, `EXPECT_CFP_EQ` to validate exposed macros or APIs.

## Dependencies
LLVM libc/test headers: `include/llvm-libc-macros/complex-macros.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`. 

## Integration Points
Registered by `libc_include_tests` and used to validate public header/macro behavior from C, C++, or the UnitTest harness.

## Risks
Header macro tests are sensitive to type-generic dispatch, language mode differences, and special floating-point constants.

## Test and Build Signals
Successful `libc_include_tests` registration, compilation, and passing UnitTest or C `assert` results are the primary signals. Direct UnitTest cases: `LlvmLibcComplexTest.VersionMacro`, `LlvmLibcComplexTest.IMacro`, `LlvmLibcComplexTest._Complex_IMacro`, `LlvmLibcComplexTest.CMPLXMacro`.
