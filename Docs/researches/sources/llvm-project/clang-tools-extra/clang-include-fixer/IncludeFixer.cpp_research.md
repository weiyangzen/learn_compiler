# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/IncludeFixer.cpp

## Purpose
Implements include-fixer parsing, sema callbacks, symbol queries, include minimization, diagnostic fix-its, and formatted replacement generation.

## Important APIs/Data Structures
Key classes/functions are local `Action`, `IncludeFixerActionFactory::runInvocation`, `IncludeFixerSemaSource::MaybeDiagnoseMissingCompleteType`, `CorrectTypo`, `minimizeInclude`, `getIncludeFixerContext`, `query`, and `createIncludeFixerReplacements`.

## Control Flow
The action creates sema manually, registers `IncludeFixerSemaSource`, parses the AST, then returns an `IncludeFixerContext`. Sema callbacks detect incomplete types or unknown identifiers, build query strings/ranges, search `SymbolIndexManager`, optionally emit diagnostics, and store matched symbols. Replacement creation inserts the best header, optionally qualifies all recorded occurrences, and lets clang-format clean/sort/format replacements.

## Dependencies
Depends on `IncludeFixer.h`, Clang compiler instance, preprocessor/header search, parser/sema, lexer/source manager, clang-format replacement utilities, and LLVM debug/raw streams.

## Integration Points
Used by the standalone tool and plugin through `IncludeFixerActionFactory`. It consumes `SymbolIndexManager` results and produces `IncludeFixerContext` plus `tooling::Replacements`.

## Risks
`ExtendNestedNameSpecifier` scans source text beyond the original token range and is explicitly marked as a hack. Only the first discovered identifier is queried in non-diagnostic mode to avoid recovery noise. Header choice is the first ranked candidate, and diagnostics currently offer only one option. Replacement conflict handling shifts positions after merge failures and should be tested carefully.

## Test/Build Signals
Tests should cover missing complete types, unknown identifiers, nested names, scoped qualifiers, macro locations, non-main-file filtering, include minimization, qualifier insertion, replacement conflicts, and clang-format cleanup. Build depends on volatile Clang Sema and Format APIs.
