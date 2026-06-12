# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionParser.h

## Purpose

`ClangExpressionParser.h` declares the `ExpressionParser` implementation that uses Clang to parse LLDB user expressions, generate LLVM IR, support code completion, apply fix-it rewrites, and prepare parsed expressions for execution.

## Important APIs and Data Structures

- `ClangExpressionParser` derives from `ExpressionParser`.
- The constructor accepts an execution scope, expression, debug-info flag, diagnostic manager, include directories, diagnostic filename, and pointer-auth override.
- Public overrides are `Complete`, `Parse`, `RewriteExpression`, and `DoPrepareForExecution`.
- `ParseInternal` is the shared parsing engine for normal parse and code completion.
- Members include `m_llvm_context`, `m_compiler`, `m_code_generator`, `m_pp_callbacks`, `m_ast_context`, `m_include_directories`, and `m_filename`.

## Control flow

The parser is constructed around a single expression and target scope. Parse setup and Clang configuration happen in the constructor; `Parse` calls `ParseInternal` to feed `m_expr.Text()` through Clang and produce IR. Completion uses the same parse path with a code-completion consumer and source position. After successful parse, `DoPrepareForExecution` releases generated IR into an execution unit and asks the IR transformation/execution stack to make it interpretable or runnable. Rewrite uses diagnostics from a previous parse to produce fixed source text.

## Dependencies

The header depends on LLDB `ExpressionParser`, `DiagnosticManager`, `ArchSpec`, `Status`, public LLDB types, LLVM `LLVMContext`, and Clang `CompilerInstance`, `CodeGenerator`, and `CodeCompleteConsumer` forward declarations. It also integrates with `IRExecutionUnit`, `TypeSystemClang`, and execution policy/state types.

## Integration points

Expression evaluation code constructs this parser for `ClangUserExpression` and related expressions. `ClangExpressionHelper` and `ClangExpressionDeclMap` are discovered through the expression's type-system helper during parsing. The execution-prep API returns `IRExecutionUnitSP`, function address bounds, and `can_interpret` to the broader expression execution pipeline.

## Risks

The object owns Clang and LLVM state for one parse lifecycle; releasing the module transfers ownership to `IRExecutionUnit`. `m_pp_callbacks` is a raw pointer into preprocessor-owned callbacks and must not outlive the compiler. Include directories and filename affect module search and diagnostic rendering. `ParseInternal` is private because callers must not bypass the diagnostic and completion contracts exposed by `Parse` and `Complete`.

## Test/Build Signals

Build signals include successful implementation of all `ExpressionParser` virtual methods. Runtime signals include expression parse success/failure counts, completions returned through `CompletionRequest`, fixed-expression output after diagnostics with fix-its, and valid execution-unit/function-address results under the requested execution policy.
