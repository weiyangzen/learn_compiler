# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_trivially_default_constructible/requirements/explicit_instantiation.cc

## Purpose
This compile-only test checks that `std::is_trivially_default_constructible` can be explicitly instantiated with only `<type_traits>` available, which guards the trait's declaration form and header self-sufficiency.

## Important APIs/data structures
Local scaffolding types: `is_trivially_default_constructible`. Local aliases and typedef names: `test_type`. Headers in play: `<type_traits>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<type_traits>`.

## Integration points
The file integrates directly with `<type_traits>` and the libstdc++ testsuite fixture types, so it guards both the public trait API and GCC's built-in trait plumbing underneath.

## Risks
A regression in compiler built-ins or cv/ref stripping rules could silently flip trait values for only a narrow class of types, which is exactly what these targeted helper types are trying to catch.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++11 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
