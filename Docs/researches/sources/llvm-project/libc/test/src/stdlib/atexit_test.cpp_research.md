# Research: sources/llvm-project/libc/test/src/stdlib/atexit_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/atexit_test.cpp` tests normal `atexit` handler registration and execution when LLVM libc's `exit` runs.

## Important APIs/Data Structures
Important APIs are `LIBC_NAMESPACE::atexit`, `LIBC_NAMESPACE::exit`, and `LIBC_NAMESPACE::_Exit`. Static state `a`, `size`, and `cpp::array<int, 256> arr` records handler execution order.

## Control Flow
The basic case registers two handlers and expects reverse-order execution. Other cases verify that an exit handler may call `_Exit`, that 32 and 256 handlers execute in reverse order using integer-sequence registration, and that a handler can register another handler which then changes the process exit behavior.

## Dependencies
Dependencies are `CPP/array`, `CPP/utility`, `_Exit`, `atexit`, `exit`, and `Test.h`. The CMake target is full-build-only and unit-test-only.

## Integration Points
It integrates the ordinary exit-handler stack with the `exit` implementation and low-level `_Exit` termination path.

## Risks
Risks include no direct test of handler table exhaustion, handler exceptions, or multi-threaded registration. Since tests terminate the process, correctness depends on test harness isolation of static state.

## Test/Build Signals
Build signal: full-build target links `exit`, `_Exit`, and `atexit`. Test signal: observed exit statuses and recorded handler order match last-in-first-out semantics.
