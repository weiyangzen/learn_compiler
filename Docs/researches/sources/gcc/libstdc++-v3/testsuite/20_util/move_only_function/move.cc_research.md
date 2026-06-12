# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/move.cc

## Purpose
This runtime test checks move construction and move assignment for `std::move_only_function`, including transfer of emptiness and the number of moves performed on wrapped stateful callables.

## Important APIs/data structures
Primary library surface: `std::move_only_function`, `std::move`. Local scaffolding types: `F`, `Counters`. Named helper/test functions: `test01`, `test02`, `main`. Local aliases and typedef names: `move_only_function`. Assertion machinery: `VERIFY`. Headers in play: `<functional>`, `<testsuite_hooks.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`, `test02`. There are 32 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes.

## Dependencies
The direct header dependencies are `<functional>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used by runtime tests in the libstdc++ testsuite harness.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++23 } }`, `// { dg-require-effective-target hosted }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
