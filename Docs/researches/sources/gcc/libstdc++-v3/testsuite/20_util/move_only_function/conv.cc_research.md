# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/conv.cc

## Purpose
This runtime test validates conversions between compatible `std::move_only_function` specializations, including signature decay, ref-qualification changes, wrapper-of-wrapper cases, and empty-state transfers.

## Important APIs/data structures
Primary library surface: `std::move_only_function`, `std::is_constructible_v`, `std::is_same_v`, `std::move`, `std::function`, `std::string_view`. Local scaffolding types: `CountedArg`, `F`. Named helper/test functions: `test01`, `test02`, `test03`, `test04`, `operator`, `test05`, `test06`, `test07`, `main`. Local aliases and typedef names: `move_only_function`. Assertion machinery: `static_assert`, `VERIFY`. Headers in play: `<functional>`, `<string_view>`, `<testsuite_hooks.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, and 1 more. There are 9 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output. There are 33 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes.

## Dependencies
The direct header dependencies are `<functional>`, `<string_view>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used by runtime tests in the libstdc++ testsuite harness.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++23 } }`, `// { dg-require-effective-target hosted }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
