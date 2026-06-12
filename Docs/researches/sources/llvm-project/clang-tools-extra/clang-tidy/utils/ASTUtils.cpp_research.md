# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ASTUtils.cpp

## Purpose
Implements shared AST utility functions used by clang-tidy checks for surrounding-function lookup, expression classification, macro-range safety, structural statement comparison, and anonymous-record field lookup.

## Important APIs/Data Structures
Exports implementations for `getSurroundingFunction`, `isBinaryOrTernary`, `exprHasBitFlagWithSpelling`, `rangeIsEntirelyWithinMacroArgument`, `rangeContainsMacroExpansion`, `rangeCanBeFixed`, `areStatementsIdentical`, and `findOutermostIndirectFieldDeclForField`.

## Control Flow
The utilities are mostly direct predicates. `getSurroundingFunction` runs an AST matcher on a statement. `exprHasBitFlagWithSpelling` recursively descends `|` binary operators and checks macro-spelled integer literals. `areStatementsIdentical` rejects nulls, class mismatches, and erroneous expressions, then compares AST profile IDs. `findOutermostIndirectFieldDeclForField` walks out of nested anonymous records and scans declarations for the matching `IndirectFieldDecl`.

## Dependencies
Depends on `ASTUtils.h`, Clang AST matchers, Clang lexer APIs, `SourceManager`, `LangOptions`, and LLVM folding/profile support through Clang AST nodes.

## Integration Points
These helpers are consumed by checks that need conservative fix-it safety or AST equivalence, including `UseStdMinMaxCheck.cpp` through `areStatementsIdentical`.

## Risks
Statement profiling is syntactic and may not match semantic equivalence. Macro-range helpers intentionally prefer safety, so they can create false negatives. `findOutermostIndirectFieldDeclForField` asserts its input is a field of an anonymous record.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Behavioral coverage is indirect through checks that use these helpers, especially macro fix-it tests and checks comparing AST subexpressions.
