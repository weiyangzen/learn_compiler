# Research: sources/llvm-project/lldb/include/lldb/Expression/ExpressionParser.h

## Purpose
Defines the base interface for language/compiler expression parsers that complete, rewrite, and prepare expressions for execution.

## Important APIs/Data Structures
`ExpressionParser` stores an `Expression &` and a debug-info generation flag. APIs include `Complete`, optional `RewriteExpression`, `PrepareForExecution`, `GetGenerateDebugInfo`, pure virtual `DoPrepareForExecution`, and private `RunStaticInitializers`.

## Control Flow
Concrete parsers compile or analyze the expression, optionally provide completions/fix-it rewrites, then `PrepareForExecution` delegates to `DoPrepareForExecution` and handles execution-unit initializer setup.

## Dependencies
Uses `CompletionRequest`, `Status`, `ExecutionContextScope`, `ExecutionContext`, `IRExecutionUnit`, `DiagnosticManager`, and LLDB execution-policy enums.

## Integration Points
Clang/Swift/other expression parsers implement this to bridge `Expression` objects to IR execution units or static interpretation.

## Risks
Execution policy must be honored: static-only, JIT-only, or opportunistic behavior changes side effects. Static initializer execution requires a valid thread context.

## Test/Build Signals
Tests should cover completions, fix-it rewrites, debug-info flag propagation, static initializer errors, and all execution-policy branches.
