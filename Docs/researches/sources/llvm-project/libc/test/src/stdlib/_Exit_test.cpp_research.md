# Research: sources/llvm-project/libc/test/src/stdlib/_Exit_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/_Exit_test.cpp` verifies that LLVM libc's `_Exit` terminates the process with the supplied status.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::_Exit(int)`. The only test uses `EXPECT_EXITS` from the unit-test framework to observe process termination.

## Control Flow
Control flow wraps `_Exit(1)` in a lambda and expects the child/test harness process to exit with status `1`. No cleanup handlers or flushing behavior are exercised because `_Exit` is immediate termination.

## Dependencies
Dependencies are `src/stdlib/_Exit.h` and `test/UnitTest/Test.h`; CMake also adds OS utility support for the full-build unit-test-only target.

## Integration Points
It integrates into `libc-stdlib-tests` only when `LLVM_LIBC_FULL_BUILD` is enabled, because exit-observing tests are marked `UNIT_TEST_ONLY`.

## Risks
Risk is narrow behavior coverage: the test only checks status propagation, not signal interactions, resource cleanup omission, or platform-specific low-level syscall paths.

## Test/Build Signals
Build signal: the full-build gated target links `_Exit`. Test signal: `EXPECT_EXITS` observes exit status `1` from the lambda.
