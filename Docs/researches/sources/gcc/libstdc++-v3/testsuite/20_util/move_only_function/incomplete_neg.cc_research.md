# Research: sources/gcc/libstdc++-v3/testsuite/20_util/move_only_function/incomplete_neg.cc

## Purpose
This negative compile test checks that `std::move_only_function` rejects result type access when the function signature involves unsupported incomplete or enum parameter types.

## Important APIs/data structures
Primary library surface: `std::move_only_function`. Local scaffolding types: `IncompleteClass`, `Enum`. Local aliases and typedef names: `result_type`. Headers in play: `<functional>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<functional>`.

## Integration points
These tests tie the new `std::move_only_function` wrapper to the callable model, ref-qualified invocation rules, ABI-visible feature-test macros, and hosted-library availability. The negative and warning directives integrate the source with DejaGnu diagnostics, so the exact failure mode matters, not just whether compilation succeeds.

## Risks
This wrapper is heavy on overload resolution and cv/ref-qualified signatures, so small template changes can create accidental wrappers-of-wrappers, invalid conversions, or the wrong invoker ABI. Negative tests also risk becoming over-permissive: if SFINAE or constraints loosen unintentionally, these files will start compiling and expose missing diagnostics.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++23 } }`, `using T1 = std::move_only_function<int(IncompleteClass)>::result_type; // { dg-error "here" }`, `using T2 = std::move_only_function<int(int, IncompleteClass)>::result_type; // { dg-error "here" }`, `using T3 = std::move_only_function<int(Enum)>::result_type; // { dg-error "here" }`, `// { dg-error "static assertion failed" "" { target *-*-* } 0 }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations. Expected hard errors are part of the pass condition.
