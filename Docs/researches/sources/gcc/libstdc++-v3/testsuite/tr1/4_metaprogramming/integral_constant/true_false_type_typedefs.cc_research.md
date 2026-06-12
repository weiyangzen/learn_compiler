# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/integral_constant/true_false_type_typedefs.cc

## Purpose
Compile-only typedef contract test for `std::tr1::true_type` and `std::tr1::false_type`. It verifies that both aliases expose the nested `value_type` and `type` members inherited from `integral_constant`.

## Important APIs/Data Structures
`std::tr1::true_type` and `std::tr1::false_type` are the public aliases under test, and the nested `value_type`/`type` chains are the actual contract being exercised.

## Control Flow
`test01()` is never executed; it exists purely to host typedef statements that must compile. The nested typedef chains intentionally recurse through `type::type` to catch broken inheritance or alias definitions.

## Dependencies
This file includes `<tr1/type_traits>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
The file validates the common structural base that every boolean trait in the TR1 header relies on.

## Risks
Because this is compile-only, it will not catch an implementation that exposes the right typedefs but the wrong boolean values.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`).
