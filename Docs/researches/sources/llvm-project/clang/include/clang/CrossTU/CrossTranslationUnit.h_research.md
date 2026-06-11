# Research: sources/llvm-project/clang/include/clang/CrossTU/CrossTranslationUnit.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CrossTU/CrossTranslationUnit.h`
Purpose: full public API for on-demand cross-translation-unit AST loading/import. Important symbols: `index_error_code`, `IndexError`, index/invocation-list parsing helpers, `shouldImport`, and the large `CrossTranslationUnitContext` with nested `ASTLoader`, `ASTLoadGuard`, and `ASTUnitStorage`. Dependencies: AST importer/shared state, macro expansion context, LLVM error/path/map utilities, compiler/AST units. Integration role: orchestrates locating external ASTs via index files, caching/loading them, importing definitions into the current AST, and surfacing config/load diagnostics. Risks/study notes: there are several failure modes encoded explicitly (index format, multiple definitions, threshold reached, invocation list errors); load limiting and cache behavior are integral, and imported declarations can be marked errored/non-new, so clients need to inspect those states.
