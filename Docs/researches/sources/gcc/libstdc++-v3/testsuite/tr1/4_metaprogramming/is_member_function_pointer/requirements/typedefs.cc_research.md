# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/is_member_function_pointer/requirements/typedefs.cc

## Purpose
Compile-only typedef contract test for `std::tr1::is_member_function_pointer`. It verifies that the trait exposes the nested aliases required by the TR1 model, rather than only a bare `value` or incomplete template shell.

## Important APIs/Data Structures
The important API is `std::tr1::is_member_function_pointer` together with its nested `value_type` and `type` members. The file deliberately forms typedef chains such as `test_type::type::value_type` and `test_type::type::type` so the compiler checks the full structural shape of the trait.

## Control Flow
`test01()` exists only as a host for typedef statements; it is never executed. Successful compilation proves that `std::tr1::is_member_function_pointer` inherits or aliases the expected `integral_constant`-style members for the sampled specialization.

## Dependencies
This file includes `<tr1/type_traits>`.

## Integration Points
This file validates the compile-time surface that generic metaprogramming code expects from `std::tr1::is_member_function_pointer`. It complements the explicit-instantiation test by checking not just availability but the nested typedef protocol used by other traits and adapters.

## Risks
Because the file is compile-only, an implementation can still pass while computing the wrong value for `std::tr1::is_member_function_pointer`. The test also samples just one specialization, so specialized edge cases can remain untested.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`). `test01()` contains typedefs only, with no runtime assertions.
