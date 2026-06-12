# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangUserExpression.h

## Purpose

`ClangUserExpression.h` declares the Clang implementation of `LLVMUserExpression`. It represents a single user-entered expression and the helper state needed to parse, materialize, execute, and retrieve its result.

## Important APIs and Data Structures

- `ClangUserExpression` derives from `LLVMUserExpression` with LLVM RTTI.
- `Parse(...)`, `Complete(...)`, `AddArguments(...)`, and `GetResultAfterDematerialization(...)` implement expression lifecycle hooks.
- `ClangUserExpressionHelper` owns a `ClangExpressionDeclMap`, `ASTStructExtractor`, and `ASTResultSynthesizer`.
- `ResultDelegate` integrates materializer persistent-result callbacks.
- Members track include directories, transformed source positions, parser, source wrapper, context object, imported C++ modules, and method/object-pointer flags.

## Control flow

The object is constructed with raw expression text, prefix, language, options, and optional context object. Parsing prepares persistent state and source, parser helper supplies decl lookup and AST transforms, execution preparation produces interpreter/JIT state, and dematerialization returns the result variable captured by the delegate.

## Dependencies

The header depends on AST result/struct helpers, Clang expression declaration/source code helpers, `IRForTarget`, LLDB `LLVMUserExpression`, `Materializer`, execution context, and forward-declared parser/value types.

## Integration points

This class is the main bridge between command/API expression evaluation and the lower-level Clang parser, declaration map, materializer, persistent state, and IR rewrite layers.

## Risks

Several flags must agree: method kind, static/instance status, need for object pointer, top-level mode, and context-object evaluation. Helper-owned decl maps are reset around parse/complete to avoid stale context but must remain live while parser operations use them.

## Test/Build Signals

Signals include parser helper RTTI compatibility, completion working through transformed source offsets, correct arguments for C++/Objective-C wrapper functions, persistent results returned after dematerialization, and stable behavior with/without C++ module imports.
