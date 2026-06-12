# Research: sources/llvm-project/libc/test/UnitTest/Test.h

## Purpose
Selects the active UnitTest backend (`LibcTest`, gtest, or zxtest) and defines shared filename/name helper macros for tests.

## Important APIs and Data Structures
macros `libc_make_test_file_path`, `STR`, `EVAL_THEN_STR`, `APPEND_LIBC_TEST`.

## Control Flow
Callers consume this file through preprocessor expansion of `libc_make_test_file_path`, `STR`, `EVAL_THEN_STR`, `APPEND_LIBC_TEST`, which injects matcher, fixture, or compatibility behavior at compile time.

## Dependencies
Public/system headers: `ZxTest.h`, `GTest.h`, `LibcTest.h`.

## Integration Points
Shared by downstream LLVM libc unit tests through `test/UnitTest/...` includes and the selected test backend.

## Risks
The main risk is drift between the test assumptions and the public or internal contracts they are intended to validate.

## Test and Build Signals
Successful compilation/linking of dependent UnitTest targets is the primary build signal; runtime value appears through dependent matcher/logging assertions.
