# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/version.cc

## Purpose
This compile-only test verifies the feature-test macro and surface availability for `std::move_only_function`.

## Important APIs/data structures
Headers in play: `<version>`. Feature-test hooks checked in source: `__cpp_lib_move_only_function`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<version>`.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability. Feature-test macro exposure is part of the integration surface too: `__cpp_lib_move_only_function`.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++23 } }`, `// { dg-require-effective-target hosted }`, `// { dg-add-options no_pch }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
