# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangFunctionCaller.h

## Purpose

`ClangFunctionCaller.h` declares the Clang implementation of LLDB's reusable function caller. It describes the wrapper strategy that uses a generated struct and Clang-compiled helper function to invoke target functions with a known signature.

## Important APIs and Data Structures

- `ClangFunctionCaller` derives from `FunctionCaller`.
- `CompileFunction(...)` compiles the wrapper function.
- `GetTypeSystemHelper()` returns the embedded `ClangFunctionCallerHelper`.
- `ClangFunctionCallerHelper` derives from `ClangExpressionHelper`, returns no decl map, and provides an AST transformer.
- `ASTStructExtractor` is a friend and helper-owned object for wrapper struct layout.

## Control flow

Callers construct the object with an execution scope, return type, target function address, argument defaults, and a name. Compilation later generates source and invokes a Clang parser; the helper transforms the AST so wrapper struct layout is captured before execution setup.

## Dependencies

The header depends on Clang expression helper APIs, LLDB `FunctionCaller`, `Address`, `Value`, `CompilerType`, process/value-object types, and forward-declared `ASTStructExtractor`.

## Integration points

This class is used when LLDB needs to call a target function outside normal user-expression text. It shares parser and JIT infrastructure with `ClangUserExpression` but has a simpler external lookup model because the wrapper should be self-contained.

## Risks

The helper must outlive parser use but be destroyed before owned parser/execution state as expected by the implementation. Since `DeclMap()` returns null, generated wrappers must not depend on expression external variable lookup.

## Test/Build Signals

Signals include successful compilation and execution of calls through `FunctionCaller`, stable struct layout extraction, and no regressions in API clients using `ExecuteFunction`, `InsertFunction`, or thread-plan call setup.
