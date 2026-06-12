# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/FindHeaders.cpp

## Purpose
Maps symbol locations to candidate provider headers and ranks them.

## Important APIs/data structures
Implements `findHeaders` and `headersForSymbol`. Uses `Hinted<Header>`, `Hints`, `SymbolLocation`, `PragmaIncludes`, standard-library recognizer headers, and queues/sets for exporter traversal.

## Control flow
Physical locations resolve to files, optionally walk non-self-contained include stacks, follow IWYU public mappings and exporter graphs, and collect hinted headers. Standard locations map to stdlib headers. `headersForSymbol` handles special symbols, locates all symbol locations, deduplicates headers by merging hints, adds name-match preference, and ranks providers.

## Dependencies
Depends on `AnalysisInternal.h`, `TypesInternal.h`, `Record.h`, `Types.h`, clang AST/source/preprocessor APIs, and clang tooling stdlib mappings.

## Integration points
Called by `walkUsed`, `analyze`, and HTML reporting to decide which headers satisfy a symbol reference.

## Risks
Provider ranking is heuristic. Special cases for ambiguous `std::move`/`std::remove`, builtin declarations, IWYU pragmas, self-contained headers, and exporter cycles are subtle.

## Test/build signals
Multiple-provider and missing-header CLI tests indirectly validate provider ranking and preservation behavior.
