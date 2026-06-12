# Research: sources/llvm-project/clang-tools-extra/clangd/IncludeCleaner.h

## Purpose
This header declares clangd's include-cleaner interface for detecting unused includes and missing direct includes, plus helper conversions shared by diagnostics and hover.

## Important APIs/data structures
- `MissingIncludeDiagInfo` stores the referenced symbol, source token range, and provider headers for a missing include.
- `IncludeCleanerFindings` groups unused direct includes and missing include records.
- `computeIncludeCleanerFindings()` performs analysis on a `ParsedAST`.
- `issueIncludeCleanerDiagnostics()` turns findings into clangd diagnostics and fixes.
- `convertIncludes()` adapts clangd include data to clang-include-cleaner includes.
- `collectMacroReferences()` exposes macro references for analysis.
- `isPreferredProvider()` answers whether a direct include is the best provider for a symbol.

## Control flow
Typical callers compute findings from a parsed AST, then issue diagnostics using the current source text, filesystem, and header filters. Hover and other features can call the helper conversion/reference/provider APIs without issuing diagnostics.

## Dependencies
The header depends on clangd diagnostics, headers, parsed AST, protocol types, clang-include-cleaner types, clang source manager, syntax token ranges, LLVM arrays/strings, and standard containers.

## Integration points
The API connects parsed AST include structure to clangd diagnostics and include-cleaner provider analysis. Header filters let configuration influence ignored headers and angled/quoted insertion choices.

## Risks
`MissingIncludeDiagInfo` stores provider order, so equality and diagnostics depend on deterministic provider vectors. `AnalyzeAngledIncludes` defaults to false, meaning many system-style includes are intentionally skipped for unused diagnostics unless explicitly enabled. Callers must pass source code matching the AST to produce valid ranges/fixes.

## Test/build signals
Tests should validate finding equality, conversion helper behavior, macro reference collection, provider preference, and diagnostic generation under different filters. Build signals include clang-include-cleaner type changes and clangd diagnostic/protocol range changes.
