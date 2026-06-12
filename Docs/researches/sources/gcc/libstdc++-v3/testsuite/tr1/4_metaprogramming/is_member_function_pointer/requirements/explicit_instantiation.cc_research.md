# Research: sources/gcc/libstdc++-v3/testsuite/tr1/4_metaprogramming/is_member_function_pointer/requirements/explicit_instantiation.cc

## Purpose
Compile-only header self-sufficiency test for `std::tr1::is_member_function_pointer`. It forces an explicit instantiation of the trait with no support headers beyond `<tr1/type_traits>`, so missing declarations or hidden dependencies fail at compile time.

## Important APIs/Data Structures
The core API is `std::tr1::is_member_function_pointer` itself. The test also introduces a local `test_type` alias and an explicit `template struct is_member_function_pointer<test_type>;` instantiation inside `namespace std::tr1`, which is the exact structural contract under test.

## Control Flow
There is no runtime path. The compiler parses the header, enters `namespace std::tr1`, declares `test_type`, and explicitly instantiates the trait template. The leading note about testing with no other includes makes header isolation part of the intent.

## Dependencies
This file includes `<tr1/type_traits>`.

## Integration Points
This file is a DejaGNU compile gate for the TR1 type-traits implementation of `std::tr1::is_member_function_pointer`. It verifies that the public header can stand alone during template instantiation, which is important for downstream headers and user translation units that include only `<tr1/type_traits>`.

## Risks
The coverage is intentionally shallow: it proves only that `std::tr1::is_member_function_pointer` is declared and instantiable for one simple type. It does not validate semantic correctness of `::type` or `::value`, corner-case specializations, or binary compatibility.

## Test/Build Signals
Build signal: compile-only via DejaGNU (`// { dg-do compile }`). There is no `main()` and no `VERIFY` usage; success is the absence of compile errors during explicit instantiation.
