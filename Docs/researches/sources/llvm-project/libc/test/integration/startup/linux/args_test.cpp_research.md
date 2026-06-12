# Research: sources/llvm-project/libc/test/integration/startup/linux/args_test.cpp

## Purpose
Linux startup test for `argc`, `argv`, and `envp` delivery to `main`.

## Important APIs/data structures
Uses `TEST_MAIN(int argc, char **argv, char **envp)` and a local `my_streq` string comparison helper.

## Control flow
The test checks the executable and configured arguments, then verifies configured environment strings are present.

## Dependencies
Depends on the startup/linux CMake `ARGS` and `ENV` values and the integration test harness.

## Integration points
Validates Linux startup code that parses the initial process stack into C `main` parameters.

## Risks
Environment order and exact argv layout are part of the test expectation.

## Test/build signals
Passing requires the CMake-provided `1 2 3`, `FRANCE=Paris`, and `GERMANY=Berlin` values to be visible at runtime.
