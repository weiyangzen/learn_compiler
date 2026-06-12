# Research: sources/llvm-project/libc/test/include/FpClassifyTest.h

## Purpose
Defines a reusable typed UnitTest fixture for the `fpclassify` math macro/function family. It centralizes checks for classification codes for NaNs, infinities, normal values, subnormals, and signed zero, letting the per-type translation units instantiate one consistent test body.

## Important APIs and Data Structures
classes/structs `FpClassifyTest`; macros `LIST_FPCLASSIFY_TESTS`; UnitTest cases `LlvmLibcFpClassifyTest.SpecialNumbers`.

## Control Flow
Per-type test files expand the fixture macro, pass a lambda for the target math macro/function, and run `testSpecialNumbers` through fixed special constants with UnitTest expectations.

## Dependencies
LLVM libc/test headers: `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `include/llvm-libc-macros/math-function-macros.h`. 

## Integration Points
Consumed by same-directory per-type math include tests that instantiate the fixture macros for float, double, or long double variants.

## Risks
Header macro tests are sensitive to type-generic dispatch, language mode differences, and special floating-point constants.

## Test and Build Signals
Successful `libc_include_tests` registration, compilation, and passing UnitTest or C `assert` results are the primary signals. Direct UnitTest cases: `LlvmLibcFpClassifyTest.SpecialNumbers`.
