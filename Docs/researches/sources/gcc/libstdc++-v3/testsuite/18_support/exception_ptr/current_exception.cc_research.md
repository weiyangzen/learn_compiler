# Research: sources/gcc/libstdc++-v3/testsuite/18_support/exception_ptr/current_exception.cc

## Purpose
This runtime test exercises `std::current_exception()` under no-active-exception, active-exception, typed-catch, nested-catch, and repeated-query scenarios.

## Important APIs/Data Structures
Important local APIs are `test01()` through `test04()`, `std::current_exception`, `std::exception_ptr`, and the testsuite `VERIFY` checks.

## Control Flow
Each helper establishes a different dynamic exception context, captures the current exception if any, and verifies nullness or identity expectations. The nested case checks that a newly thrown inner exception yields a distinct exception_ptr while the outer one remains recoverable after the inner catch.

## Dependencies
Dependencies are `<exception>` and `<testsuite_hooks.h>` under C++11 mode.

## Integration Points
It provides baseline behavioral coverage for one of the core exception_ptr capture APIs.

## Risks
One check explicitly notes that repeated-pointer identity after nested catches is an implementation guarantee rather than a standard mandate.

## Test/Build Signals
Runtime signal: // { dg-do run { target c++11 } }.
