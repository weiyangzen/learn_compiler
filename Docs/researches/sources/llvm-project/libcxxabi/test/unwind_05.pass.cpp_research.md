# Research: sources/llvm-project/libcxxabi/test/unwind_05.pass.cpp

## Purpose
Tests dynamic exception specification handling when `std::unexpected` rethrows and the specification permits `std::bad_exception` substitution.

## Important APIs/Data Structures
Defines counted `A`, `B`, and `C` stack objects, `f1() throw(long, char, double, std::bad_exception)`, `f2()` that throws `int`, and `u_handler()` that performs a bare `throw;`.

## Control Flow
The thrown `int` violates `f1`'s specification, the unexpected handler rethrows it, and the runtime substitutes `std::bad_exception` because that type is allowed. `main` catches `std::bad_exception` and checks cleanup counters.

## Dependencies
Direct includes/imports: exception, stdlib.h, assert.h. Lit annotations: UNSUPPORTED: no-exceptions; REQUIRES: c++03 || c++11 || c++14. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
The bad-exception substitution path is easy to break while modernizing away deprecated exception specifications. Cleanup must still occur exactly once across the unexpected-handler transition.

## Test/Build Signals
Unsupported for `no-exceptions` and requires C++03/C++11/C++14. Success is catching `std::bad_exception` and seeing all stack-object counters return to zero.

