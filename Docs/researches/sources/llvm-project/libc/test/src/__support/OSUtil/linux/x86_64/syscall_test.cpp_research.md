# Research: sources/llvm-project/libc/test/src/__support/OSUtil/linux/x86_64/syscall_test.cpp

## Purpose
This file checks the compile-time API signatures for x86_64 `syscall_impl` overloads.

## Important APIs/Data Structures
It uses `LIBC_NAMESPACE::syscall_impl<long>` and wraps lambdas in `LIBC_NAMESPACE::cpp::function` for arities from zero to six syscall arguments, plus a pointer argument case.

## Control Flow
The single test constructs function objects with lambdas that call `syscall_impl<long>` using increasing argument counts. The functions are not invoked; successful compilation is the assertion.

## Dependencies
It depends on `CPP/functional.h`, `OSUtil/syscall.h`, and the unit test framework. The CMake file suppresses unused variable warnings.

## Integration Points
This protects the x86_64 syscall helper API used by libc syscall wrappers. Actual runtime behavior is delegated to wrapper-specific tests such as mmap/open/etc.

## Risks
Because the lambdas are not invoked, this test cannot catch register assignment or syscall runtime bugs. It only catches type and overload regressions.

## Test/Build Signals
Passing compile and test execution indicate the syscall helper is callable with supported argument counts and non-long pointer arguments.
