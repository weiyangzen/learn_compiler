# Research: sources/llvm-project/libc/test/UnitTest/ZxTest.h

## Purpose
Adapts Fuchsia zxtest to the LLVM libc testing abstraction by aliasing the fixture type, mapping death-test syntax, and advertising that matchers are unavailable.

## Important APIs and Data Structures
macros `WITH_SIGNAL`, `EXPECT_DEATH`, `LIBC_TEST_HAS_MATCHERS`.

## Control Flow
Callers consume this file through preprocessor expansion of `WITH_SIGNAL`, `EXPECT_DEATH`, `LIBC_TEST_HAS_MATCHERS`, which injects matcher, fixture, or compatibility behavior at compile time.

## Dependencies
LLVM libc/test headers: `src/__support/macros/config.h`, `zxtest/zxtest.h`. 

## Integration Points
Shared by downstream LLVM libc unit tests through `test/UnitTest/...` includes and the selected test backend.

## Risks
The main risk is drift between the test assumptions and the public or internal contracts they are intended to validate.

## Test and Build Signals
Successful compilation/linking of dependent UnitTest targets is the primary build signal; runtime value appears through dependent matcher/logging assertions.
