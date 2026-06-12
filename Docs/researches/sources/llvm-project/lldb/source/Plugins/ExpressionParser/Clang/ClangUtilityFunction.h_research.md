# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangUtilityFunction.h

## Purpose

`ClangUtilityFunction.h` declares the Clang-backed `UtilityFunction` implementation used for helper code injected into the debuggee.

## Important APIs and Data Structures

- `ClangUtilityFunction` derives from `UtilityFunction` with LLVM RTTI.
- `Install(...)` parses and inserts the helper into a process.
- `GetTypeSystemHelper()` exposes a nested `ClangUtilityFunctionHelper`.
- The helper owns a `ClangExpressionDeclMap` and returns no AST transformer.
- `ResetDeclMap(...)` prepares lookup/materialization state with optional result retention.

## Control flow

Clients construct the utility with full function text, name, and debug-info preference, then call `Install` with an execution context. The helper provides external lookup state during parsing and is reset after installation.

## Dependencies

The header depends on `ClangExpressionHelper`, LLDB `UtilityFunction`, forward declarations for expression/target types, and standard containers/strings.

## Integration points

This class is consumed by dynamic checker functions and other Clang expression support that needs reusable target-resident code outside the user-expression wrapper path.

## Risks

Because `ASTTransformer` returns null, utility function text must already be a complete and suitable translation unit. The helper's decl map lifetime must bracket parser use only.

## Test/Build Signals

Signals include helper functions compiling through the Clang expression parser, valid JIT addresses after installation, and no persistent-result side effects from utility-function parsing.
