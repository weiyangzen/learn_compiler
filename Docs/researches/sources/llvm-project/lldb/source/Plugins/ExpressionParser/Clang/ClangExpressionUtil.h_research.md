# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionUtil.h

## Purpose

`ClangExpressionUtil.h` declares Clang expression helper utilities shared by source generation and declaration lookup. Its current public utility detects lambda closure value objects that captured a real `this` pointer.

## Important APIs and Data Structures

- Namespace: `lldb_private::ClangExpressionUtil`.
- `lldb::ValueObjectSP GetLambdaValueObject(StackFrame *frame)` returns the lambda artificial class value object when it contains a captured `this`; otherwise it returns null.
- The header documents Clang's lambda representation as an artificial class with capture members and an `operator()`.

## Control flow

Callers pass the current stack frame while evaluating an expression. The implementation inspects the frame's `this` value object and determines whether it represents a lambda closure with a captured outer `this`.

## Dependencies

The header depends on `lldb/lldb-private.h` for `StackFrame` and `ValueObjectSP` declarations.

## Integration points

`ClangExpressionSourceCode` uses the API while deciding which lambda captures need local using declarations. `ClangExpressionDeclMap` uses it while resolving local variables from lambda captures. Both paths must agree on the same captured-lambda heuristic.

## Risks

The API exposes a narrow Clang-specific debug-info convention. It does not describe ownership beyond returning a shared pointer and does not handle null frames by contract. Any additional utility added here should remain independent of full parser state to keep it reusable from source generation and lookup code.

## Test/Build Signals

Build signals include successful inclusion from both parser source-generation and declaration-map code. Runtime signals include correct expression behavior in lambdas with captured `this`, lambdas without captured `this`, and normal C++ member functions where the frame `this` is not a closure value.
