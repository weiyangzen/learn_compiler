# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/cons.cc

## Purpose
This compile-only test checks the construction constraints for `std::move_only_function`, including which callable shapes are accepted for each target signature and which instantiations remain intentionally ill-formed. Source-side regression markers include `move_only_function<void()> f4(std::in_place_type<I>, // PR libstdc++/102825`.

## Important APIs/data structures
Primary library surface: `std::move_only_function`, `std::is_constructible_v`, `std::is_copy_constructible_v`, `std::is_nothrow_default_constructible_v`, `std::is_nothrow_move_constructible_v`, `std::is_nothrow_constructible_v`, `std::nullptr_t`, `std::in_place_type_t`, `std::initializer_list`, `std::in_place_type`, and 1 more. Local scaffolding types: `Q`, `R`, `F`, `G`, `H`, `I`. Named helper/test functions: `operator`, `test_instantiation`. Local aliases and typedef names: `move_only_function`, `is_constructible_v`, `is_copy_constructible_v`, `is_nothrow_default_constructible_v`, `is_nothrow_move_constructible_v`, `is_nothrow_constructible_v`, `nullptr_t`, `in_place_type_t`. Assertion machinery: `static_assert`. Headers in play: `<functional>`. Feature-test hooks checked in source: `__cpp_lib_move_only_function`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build. There are 39 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output.

## Dependencies
The direct header dependencies are `<functional>`.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability. Feature-test macro exposure is part of the integration surface too: `__cpp_lib_move_only_function`.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++23 } }`, `// { dg-require-effective-target hosted }`, `// { dg-add-options no_pch }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
