# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/AnalysisInternal.h

## Purpose
Declares internal building blocks for include-cleaner's analysis pipeline.

## Important APIs/data structures
Declares `walkAST`, `findHeaders`, `locateSymbol`, and `writeHTMLReport`.

## Control flow
The header documents the internal chain from AST node to symbol, symbol to location, location to header, and optional HTML rendering.

## Dependencies
Depends on `TypesInternal.h`, public analysis/record/types headers, clang language/preprocessor/source declarations, and LLVM callbacks.

## Integration points
Used by library implementation files and the standalone tool, which includes it for HTML reporting and internal action wiring.

## Risks
Because it is internal, API stability is lower. The tool includes it directly with a FIXME, coupling the CLI to non-public internals.

## Test/build signals
Successful library/tool compilation validates declarations; behavior is covered through component tests.
