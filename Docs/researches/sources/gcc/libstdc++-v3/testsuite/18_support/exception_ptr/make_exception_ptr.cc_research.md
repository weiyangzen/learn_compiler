# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception_ptr/make_exception_ptr.cc

## Purpose
This runtime test checks that `std::make_exception_ptr` returns a non-null `exception_ptr` when given an ordinary value.

## Important APIs/Data Structures
The key API is `std::make_exception_ptr(0)`, observed through the nullable handle semantics of `std::exception_ptr` and `VERIFY`.

## Control Flow
The helper creates an exception_ptr from an integer and verifies it is not equal to null. `main()` simply runs that helper.

## Dependencies
Dependencies are `<exception>` and the testsuite hooks under C++11 mode.

## Integration Points
It provides baseline coverage for the exception capture factory function.

## Risks
Minimal scope; it checks existence of capture, not later rethrow behavior.

## Test/Build Signals
Runtime signal: // { dg-do run { target c++11 } }.
