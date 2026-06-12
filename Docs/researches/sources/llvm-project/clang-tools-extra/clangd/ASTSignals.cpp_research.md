# Research: sources/llvm-project/clang-tools-extra/clangd/ASTSignals.cpp

## Purpose
`ASTSignals.cpp` derives lightweight, asynchronously cached signals from a parsed AST for clangd features that may not have direct AST access later.

## Important APIs/data structures
- `ASTSignals::derive(const ParsedAST &)` is the single implementation entry point.
- It computes `InsertionDirective` through `preferredIncludeDirective()`.
- It fills `ReferencedSymbols` by counting explicit references in the main file.
- It fills `RelatedNamespaces` by counting distinct referenced symbols whose declaration context is a non-anonymous namespace.

## Control flow
The function opens a trace span, initializes default signals, computes preferred include directive from the TU path, language options, main-file includes, and local top-level declarations, then calls `findExplicitReferences()`. For each reference target in the main file with a valid symbol ID, it increments the symbol count and, on first sighting of a symbol, increments the namespace count if applicable.

## Dependencies
The implementation depends on `AST.h`, `FindTarget.h`, `Headers.h`, `support/Trace.h`, Objective-C declarations, `ParsedAST`, source-manager main-file checks, and symbol ID utilities.

## Integration points
The resulting `ASTSignals` inform features such as code-completion ranking and include insertion decisions that consume stale but useful file-local AST context.

## Risks
Signals are explicitly stale and may be absent. Only explicit references in the main file are counted; references from headers or implicit AST nodes are ignored. Symbol IDs that cannot be generated are skipped, and namespace counts are per distinct symbol rather than per reference.

## Test/build signals
Tests should cover include directive preference, reference counting, duplicate references, anonymous namespace exclusion, main-file filtering, invalid symbol IDs, and trace-safe execution.
