# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTStructExtractor.h

## Purpose
`ASTStructExtractor.h` declares the `ASTStructExtractor` `SemaConsumer`, which extracts Clang-computed layout information for a wrapper function's argument structure.

## Important APIs and Data Structures
The public API includes construction with a passthrough consumer, structure name, and `ClangFunctionCaller &`; standard AST/Sema consumer forwarding methods; and private extraction helpers. Data members hold `ASTContext`, passthrough `ASTConsumer`/`SemaConsumer`, active `Sema`, the target `ClangFunctionCaller`, and the requested structure name.

## Control flow
The declared consumer observes top-level declarations, identifies the wrapper function, extracts its embedded structure, forwards AST events downstream, and stores no independent result beyond populating `ClangFunctionCaller`.

## Dependencies
The header depends on `ClangExpressionVariable`, `ClangFunctionCaller`, and Clang `SemaConsumer`.

## Integration points
It is used by function-call expression compilation to bridge Clang AST layout decisions into LLDB's call materialization logic.

## Risks
The class mutates `ClangFunctionCaller` internals by reference, so caller lifetime and friend/access assumptions matter. As with other consumers, raw Clang pointers require parser-managed lifetimes.

## Test/build signals
Signals include compile compatibility with Clang consumer APIs and function-call tests validating argument member offsets, structure size, and return storage layout.
