# Research: sources/gcc/libstdc++-v3/testsuite/20_util/logical_traits/requirements/explicit_instantiation.cc

## Purpose
This compile-only test checks that the logical trait templates can be explicitly instantiated, which validates their declarations and the availability of the primary templates in `<type_traits>`.

## Important APIs/data structures
Local scaffolding types: `conjunction`, `disjunction`, `negation`. Headers in play: `<type_traits>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<type_traits>`.

## Integration points
These tests sit at the boundary between standard logical traits and libstdc++'s internal meta-programming helpers, especially in the short-circuit file that names `std::__and_`, `std::__or_`, and `std::__not_`.

## Risks
The main risk is accidental eager instantiation: if short-circuiting or inheritance-from-first-failing-type changes, valid user code can become ill-formed or lose important metadata.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++17 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
