# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/BracesAroundStatement.h

## Purpose
Declares the brace-insertion hint type and helper function used by checks that add braces around statements.

## Important APIs/Data Structures
Defines `BraceInsertionHints` with diagnostic position, optional opening/closing brace positions, conversion to bool, `offersFixIts`, `resultingCompoundLineExtent`, `openingBraceFixIt`, and `closingBraceFixIt`. Declares `getBraceInsertionsHints`.

## Control Flow
The header provides constructors that represent no hint, diagnostic-only hint, or full fix-it hint. Runtime behavior is implemented in the `.cpp` file.

## Dependencies
Includes Clang `Stmt`, `Diagnostic`, `SourceLocation`, and `SourceManager` types.

## Integration Points
Part of `clangTidyUtils`; checks call `getBraceInsertionsHints` and then use the `FixItHint` accessors when a diagnostic is emitted.

## Risks
The class stores `StringRef ClosingBrace`, so callers rely on the implementation passing stable string literals. Invalid source locations distinguish diagnostic-only from fix-it-producing cases.

## Test/Build Signals
Compilation validates API use. Behavioral signals are downstream check tests for brace insertion.
