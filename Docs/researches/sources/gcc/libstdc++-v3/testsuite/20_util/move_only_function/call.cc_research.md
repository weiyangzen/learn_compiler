# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/call.cc

## Purpose
This runtime test exercises `std::move_only_function` invocation semantics across cv/ref-qualified call signatures, function pointers, incomplete parameter types allowed by the interface, and aliasing safety when wrappers nest.

## Important APIs/data structures
Primary library surface: `std::move_only_function`, `std::is_same_v`, `std::is_invocable_v`, `std::is_nothrow_invocable_v`, `std::invoke_result_t`, `std::move`, `std::as_const`. Local scaffolding types: `F`, `Incomplete`, `CompleteEnum`, `EmptyIdFunc`, `Composed`. Named helper/test functions: `test01`, `operator`, `test02`, `test03`, `test04`, `test05`, `test_params`, `test_aliasing`, `main`. Local aliases and typedef names: `move_only_function`, `is_same_v`, `is_invocable_v`, `is_nothrow_invocable_v`, `invoke_result_t`. Assertion machinery: `static_assert`, `VERIFY`. Headers in play: `<functional>`, `<utility>`, `<testsuite_hooks.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`, `test02`, `test03`, `test04`, `test05`, `test_params`, and 1 more. There are 31 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output. There are 46 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes.

## Dependencies
The direct header dependencies are `<functional>`, `<utility>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used by runtime tests in the libstdc++ testsuite harness.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++23 } }`, `// { dg-require-effective-target hosted }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
