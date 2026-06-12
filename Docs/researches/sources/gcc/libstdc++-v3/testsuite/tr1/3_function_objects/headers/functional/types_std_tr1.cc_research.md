# Research: sources/gcc/libstdc++-v3/testsuite/tr1/3_function_objects/headers/functional/types_std_tr1.cc

## Purpose
Compile-only namespace exposure test for `<tr1/functional>`. It verifies that `std::tr1::bad_function_call` is publicly reachable and can be named from user code.

## Important APIs/Data Structures
The single exercised API is `std::tr1::bad_function_call`, imported into a separate `gnu` namespace through a `using` declaration.

## Control Flow
Compilation is the entire test. If the header fails to declare the exception type in the promised namespace, the `using` declaration becomes ill-formed.

## Dependencies
This file includes `<tr1/functional>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
The file complements the larger synopsis test with a focused namespace-access check for a concrete public type.

## Risks
It proves only lookup and naming, not exception behavior, inheritance, or interoperability with `std::function`-style call failure paths.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
