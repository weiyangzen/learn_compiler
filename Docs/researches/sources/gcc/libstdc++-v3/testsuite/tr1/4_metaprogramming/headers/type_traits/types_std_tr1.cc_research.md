# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/headers/type_traits/types_std_tr1.cc

## Purpose
Compile-only namespace exposure check for `<tr1/type_traits>`. It verifies that `true_type` and `false_type` are exported from `std::tr1` exactly where user code expects them.

## Important APIs/Data Structures
The exercised APIs are `std::tr1::true_type` and `std::tr1::false_type`, imported through `using` declarations into a separate namespace.

## Control Flow
There is no runtime code. Successful compilation proves the aliases are declared and publicly visible.

## Dependencies
This file includes `<tr1/type_traits>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This is a focused surface test that complements the larger synopsis file with concrete name lookup on the most basic helper aliases.

## Risks
It confirms visibility only. It does not inspect the aliases' inheritance from `integral_constant` or any nested typedef contract.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
