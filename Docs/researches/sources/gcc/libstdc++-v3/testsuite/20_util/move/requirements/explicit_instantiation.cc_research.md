# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move/requirements/explicit_instantiation.cc

## Purpose
This compile-only test checks that `std::move` can participate in explicit instantiation scenarios without additional headers beyond the standard utility surface.

## Important APIs/data structures
Primary library surface: `std::remove_reference`. Local aliases and typedef names: `test_type`. Headers in play: `<utility>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<utility>`.

## Integration points
The test integrates the standard library facility under test with the GCC/libstdc++ testsuite harness and any helper types declared locally.

## Risks
The main regression risk is that a library or compiler change could alter the intended overload resolution, trait result, object model property, or runtime behavior captured by this focused test.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++11 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
