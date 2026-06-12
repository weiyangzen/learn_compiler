# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionSourceCode.h

## Purpose

`ClangExpressionSourceCode.h` declares the Clang expression source generator that turns user expression text into parseable Clang source with LLDB wrapper code.

## Important APIs and Data Structures

- `ClangExpressionSourceCode` derives from `ExpressionSourceCode`.
- Static strings `g_prefix_file_name`, `g_expression_prefix`, and `g_expression_suffix` name and delimit generated wrapper code.
- `WrapKind` distinguishes C++ member functions, Objective-C instance methods, Objective-C static methods, and non-member functions.
- `CreateWrapped` constructs the standard `$__lldb_expr` wrapper generator.
- `GetText` emits final source from execution context, local injection flags, module imports, and qualifier policy.
- `GetOriginalBodyBounds` maps transformed source back to the original body range.
- `AddLocalVariableDecls` is the private helper for local-variable using declarations.

## Control flow

Callers create a wrapped source object with filename, prefix, body, and wrap kind. At parse time they call `GetText`, which composes the wrapper and stores it in an output string. After parse diagnostics or fix-its, callers can use `GetOriginalBodyBounds` to locate the user body within transformed text.

## Dependencies

The header depends on generic LLDB expression source classes, `Expression`, LLDB enumerations, LLVM `ArrayRef` and `StringRef`, and forward declarations for `ExecutionContext`.

## Integration points

`ClangUserExpression` owns or uses this class to produce `Expression::Text()` for `ClangExpressionParser`. `ClangExpressionDeclMap` must understand the special wrapper names emitted by `GetText`. Diagnostic rendering and expression rewrite code depend on the source markers defined here and implemented in the `.cpp`.

## Risks

The wrap kind affects generated language constructs and implicit object handling; choosing the wrong kind can make otherwise valid expressions fail to parse. `GetText` receives both local-injection and qualifier-ignore flags, so call sites must pass values consistent with expression options and decl-map construction. Body-bound detection depends on marker uniqueness.

## Test/Build Signals

Build signals include successful use through the base `ExpressionSourceCode` interface. Runtime signals include correct source generation for all wrap kinds, local-variable injection behavior, module imports, and accurate original-body range recovery for diagnostics and rewrites.
