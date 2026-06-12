# Research: sources/llvm-project/libc/test/src/stdlib/exit_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/exit_test.cpp` checks that LLVM libc's `exit` terminates with the requested status in the simplest no-handler case.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::exit(int)`, observed through `EXPECT_EXITS`.

## Control Flow
Control flow wraps `exit(1)` in a lambda. The unit-test harness runs it as an exit test and asserts that the observable process status is `1`.

## Dependencies
Dependencies are `src/stdlib/exit.h` and `test/UnitTest/Test.h`; CMake links `libc.src.stdlib.exit` and `_Exit` for the full-build unit-test-only target.

## Integration Points
It integrates the normal exit path into `libc-stdlib-tests`; richer handler behavior is covered by `atexit_test.cpp`.

## Risks
Risk is narrow coverage: no handlers, flushing, or cleanup paths are checked here. It is a smoke test for status propagation.

## Test/Build Signals
Build signal: full-build unit-test target links. Test signal: `EXPECT_EXITS` observes status `1`.
