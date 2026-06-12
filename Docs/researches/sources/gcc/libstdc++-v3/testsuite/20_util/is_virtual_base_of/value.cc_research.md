# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_virtual_base_of/value.cc

## Purpose
This file validates the new C++26 `std::is_virtual_base_of` trait and its feature-test macro, with a small inheritance lattice that distinguishes virtual from non-virtual bases.

## Important APIs/data structures
Primary library surface: `std::is_virtual_base_of`, `std::is_virtual_base_of_v`. Local scaffolding types: `B`, `X`, `Y`, `Z`, `AA`. Named helper/test functions: `test`, `test01`. Assertion machinery: `static_assert`. Headers in play: `<type_traits>`. Feature-test hooks checked in source: `__cpp_lib_is_virtual_base_of`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build. There are 9 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output.

## Dependencies
The direct header dependencies are `<type_traits>`.

## Integration points
The file integrates directly with `<type_traits>` and the libstdc++ testsuite fixture types, so it guards both the public trait API and GCC's built-in trait plumbing underneath. Feature-test macro exposure is part of the integration surface too: `__cpp_lib_is_virtual_base_of`.

## Risks
A regression in compiler built-ins or cv/ref stripping rules could silently flip trait values for only a narrow class of types, which is exactly what these targeted helper types are trying to catch.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++26 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
