# Research: sources/llvm-project/libc/test/include/IsNormalTest.h

## Purpose
Defines a reusable typed UnitTest fixture for the `isnormal` math macro/function family. It centralizes checks for normal results for normal, subnormal, zero, infinity, and NaN values, letting the per-type translation units instantiate one consistent test body.

## Important APIs and Data Structures
classes/structs `IsNormalTest`; macros `LIST_ISNORMAL_TESTS`; UnitTest cases `LlvmLibcIsNormalTest.SpecialNumbers`.

## Control Flow
Per-type test files expand the fixture macro, pass a lambda for the target math macro/function, and run `testSpecialNumbers` through fixed special constants with UnitTest expectations.

## Dependencies
LLVM libc/test headers: `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `include/llvm-libc-macros/math-function-macros.h`. 

## Integration Points
Consumed by same-directory per-type math include tests that instantiate the fixture macros for float, double, or long double variants.

## Risks
Header macro tests are sensitive to type-generic dispatch, language mode differences, and special floating-point constants.

## Test and Build Signals
Successful `libc_include_tests` registration, compilation, and passing UnitTest or C `assert` results are the primary signals. Direct UnitTest cases: `LlvmLibcIsNormalTest.SpecialNumbers`.
