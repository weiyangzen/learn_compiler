# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangUserExpression.cpp

## Purpose

`ClangUserExpression.cpp` implements LLDB's main Clang-backed user-expression lifecycle: context scanning, source wrapping, module import setup, parsing, execution preparation, completion, argument materialization, and parse-diagnostic cleanup.

## Important APIs and Data Structures

- `ScanContext(...)` detects whether the expression should be wrapped as C, C++ member, Objective-C instance, or Objective-C static method.
- `SetupPersistentState(...)`, `SetupDeclVendor(...)`, `SetupCppModuleImports(...)`, and `CreateSourceCode(...)` prepare parsing state.
- `TryParse(...)` owns the parse and `PrepareForExecution` step.
- `Parse(...)` adds fallback C++ module retry and registers execution units/JIT debug modules.
- `Complete(...)` builds transformed source and invokes parser completion.
- `AddArguments(...)` passes `this`, `self`, `_cmd`, and the materializer struct address.
- `ClangUserExpressionHelper` owns the `ClangExpressionDeclMap` and `ASTResultSynthesizer`.
- `ResultDelegate` records the persistent result variable after dematerialization.

## Control flow

Construction sets C++/Objective-C allowance from the requested source language. Parsing installs context, obtains Clang persistent state, scans the current frame and declaration context, applies an Objective-C cast workaround, optionally auto-loads Clang modules, creates a wrapped source body, and invokes `TryParse`. `TryParse` creates a `Materializer`, resets the decl map, checks process suitability, parses with `ClangExpressionParser`, applies fix-its on failure, and prepares IR for interpretation/JIT on success. The public parse path can retry with `std` module imports when target fallback mode is enabled.

## Dependencies

This file depends on many Clang expression components (`ClangExpressionParser`, `ClangExpressionDeclMap`, source wrapping, module config, persistent variables), Clang AST declarations/diagnostics, LLDB execution context, target/process/thread/JIT module APIs, symbol/debug-info context, materialization, and LLVM utility helpers.

## Integration points

It coordinates the full expression pipeline used by the `expr` command and API expression evaluation. It consumes persistent target state, declaration vendors, module configuration, parser/JIT infrastructure, and result materialization. It also registers JIT modules with the target images when debug info is generated.

## Risks

Context detection depends on debug info validity for `this`/`self`; missing or invalid object pointers degrade to generic context or substitute null with warnings. Fallback module retry intentionally suppresses first-attempt diagnostics only when retry succeeds. Source-position translation for completion depends on wrapper bounds. Top-level expressions avoid wrapping and do not support C++ module fallback.

## Test/Build Signals

Signals include successful expression evaluation in free functions, C++ methods, Objective-C methods, lambdas/captured-object contexts, code completion locations, persistent result creation, fix-it rewriting, module fallback behavior, and JIT debug module registration.
