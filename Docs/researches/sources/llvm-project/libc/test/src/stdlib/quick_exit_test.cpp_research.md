# Research: sources/llvm-project/libc/test/src/stdlib/quick_exit_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/quick_exit_test.cpp` smoke-tests LLVM libc's `quick_exit` process termination path.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::quick_exit(int)`, observed through `EXPECT_EXITS`.

## Control Flow
Control flow wraps `quick_exit(1)` in a lambda and asserts that the process exits with status `1`. Registered handler behavior is covered separately by `at_quick_exit_test.cpp`.

## Dependencies
Dependencies are `src/stdlib/exit.h`, `src/stdlib/quick_exit.h`, and `Test.h`; CMake also includes `libc.include.stdlib` and gates this file behind `LLVM_LIBC_FULL_BUILD`.

## Integration Points
It integrates the quick-exit primitive into the full-build unit-test suite.

## Risks
Risk is narrow coverage: no registered quick-exit handlers, cleanup, or interaction with ordinary `atexit` handlers is inspected here.

## Test/Build Signals
Build signal: full-build target links. Test signal: `EXPECT_EXITS` observes status `1`.
