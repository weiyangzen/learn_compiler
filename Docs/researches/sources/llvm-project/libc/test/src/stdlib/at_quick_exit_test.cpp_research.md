# Research: sources/llvm-project/libc/test/src/stdlib/at_quick_exit_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/at_quick_exit_test.cpp` tests registration and execution ordering for `at_quick_exit` handlers when `quick_exit` runs.

## Important APIs/Data Structures
Important APIs are `LIBC_NAMESPACE::at_quick_exit`, `LIBC_NAMESPACE::quick_exit`, and `LIBC_NAMESPACE::_Exit`. The file uses static state `a`, `size`, and `cpp::array<int, 256> arr` to observe handler side effects.

## Control Flow
Basic tests register two handlers and expect last-in-first-out execution. Additional tests verify that a handler can call `_Exit`, that 32 and 256 registered handlers run in reverse registration order via integer-sequence expansion, and that a handler registering another quick-exit handler can affect the final exit status.

## Dependencies
Dependencies are `CPP/array`, `CPP/utility`, `_Exit`, `at_quick_exit`, `quick_exit`, and `Test.h`. CMake gates the file behind `LLVM_LIBC_FULL_BUILD` and marks it unit-test-only.

## Integration Points
It integrates the quick-exit registration table with the process termination path in `libc-stdlib-tests`.

## Risks
Risks include reliance on global static state and death/exit-test isolation. The test does not cover registration failure capacity beyond 256 handlers or concurrency around registration.

## Test/Build Signals
Build signal: full-build unit-test target compiles with support array utilities. Test signal: `EXPECT_EXITS` observes status `0` or `1` according to handler order and nested registration behavior.
