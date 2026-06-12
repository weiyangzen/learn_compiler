# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception_ptr/lifespan.cc

## Purpose
This runtime test checks the lifetime rules for exception objects captured by `std::exception_ptr`, ensuring destruction happens only after all owning handles and active exception states are gone.

## Important APIs/Data Structures
Important local types and helpers are `destructing`, the global `may_destruct` flag, `test01()` through `test06()`, `test05_helper()`, `test06_helper()`, `test99()`, the global `std::exception_ptr gep`, and the `VERIFY` in the destructor.

## Control Flow
Each helper creates a different ownership pattern: direct throw/catch, temporary `current_exception()` capture, surviving `exception_ptr` beyond the catch, rethrow through `rethrow_exception`, plain `throw;`, and finally a global survivor. The destructor asserts that destruction occurs only when the test has explicitly allowed it.

## Dependencies
Dependencies are `<exception>` and the testsuite hook macros.

## Integration Points
It directly probes the ownership and reference-counting contract behind exception_ptr, which is central to safe delayed rethrowing.

## Risks
This is a behavioral lifetime test rather than a simple API check, so failures can be subtle and runtime-specific. The global survivor case is especially useful for catching late-destruction mistakes.

## Test/Build Signals
Runtime signal: // { dg-do run { target c++11 } }.
