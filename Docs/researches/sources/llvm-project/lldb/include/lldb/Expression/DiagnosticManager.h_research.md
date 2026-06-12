# Research: sources/llvm-project/lldb/include/lldb/Expression/DiagnosticManager.h

## Purpose
Collects, formats, transfers, and converts expression diagnostics and fixed-expression text.

## Important APIs/Data Structures
`ExpressionError` wraps expression-result errors with diagnostic details and clone/log support. `DiagnosticOrigin` distinguishes LLDB, Clang, Swift, LLVM, and unknown sources. `Diagnostic` stores origin, compiler id, severity, message detail, fix-it availability, and append behavior. `DiagnosticManager` owns a list of diagnostics and fixed expression string with add, consume, printf/string, append, error conversion, dump, clear, and accessor APIs.

## Control Flow
Parsers/checkers add diagnostics during expression processing. Managers can be consumed into another manager, printed for users, converted into `llvm::Error`, or used for fix-it rewrites through stored fixed expression text.

## Dependencies
Uses host diagnostic rendering, `FileSpec`, `Status`, LLDB severity/expression-result enums, LLVM errors/string utilities, and `Log`.

## Integration Points
Expression parsers, rewrite/fix-it support, command error reporting, and status conversion use this diagnostic aggregation layer.

## Risks
Diagnostics from different compilers carry origin-specific IDs and details. Consuming managers clears the source, which must be expected by callers.

## Test/Build Signals
Tests should cover multiple diagnostics, severity formatting, fix-it detection, consume semantics, `ExpressionError` details, and fixed-expression storage.
