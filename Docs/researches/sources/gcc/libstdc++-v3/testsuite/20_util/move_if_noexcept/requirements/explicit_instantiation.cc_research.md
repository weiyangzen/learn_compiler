# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_if_noexcept/requirements/explicit_instantiation.cc

## Purpose
This compile-only test checks that `std::move_if_noexcept` is available for explicit instantiation-style use.

## Important APIs/data structures
Primary library surface: `std::conditional`, `std::is_nothrow_move_constructible`, `std::is_copy_constructible`. Local aliases and typedef names: `test_type`. Headers in play: `<utility>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<utility>`.

## Integration points
The test integrates the standard library facility under test with the GCC/libstdc++ testsuite harness and any helper types declared locally.

## Risks
The key risk is returning the wrong value category, which can silently switch a copy path to a move path and break strong exception guarantees in higher-level containers.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++11 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
