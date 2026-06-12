# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/DiagnosticsTests.cpp

## Purpose
This file is the main clangd diagnostics test suite. It verifies conversion of Clang and clang-tidy diagnostics into clangd `Diag` objects, fix-it construction, note handling, configuration suppression, include-fixer behavior, diagnostics in headers, LSP diagnostic conversion, diagnostic tags, include-cleaner diagnostics, and multiple crash/regression scenarios.

## Important APIs/Data Structures
- `TestTU` and `ParsedAST`: build translation units and expose `getDiagnostics()`.
- `clangd::Diag`, `Note`, `Fix`, `TextEdit`, `Range`, `Position`, and `Diagnostic`: core diagnostic and LSP-facing structures.
- `toLSPDiags()`, `getSeverity()`, and `getDiagnosticDocURI()`: transform internal diagnostics into protocol diagnostics and documentation links.
- `Config` and `WithContextValue`: apply diagnostic suppression and include-cleaner policy.
- `TidyProvider`, `addTidyChecks()`, `disableUnusableChecks()`, and local `addClangArgs()`: configure clang-tidy and warning-related behavior.
- `SymbolIndex`, `MemIndex`, `SymbolSlab`, `RefSlab`, `RelationSlab`, and local `buildIndexWithSymbol()`: provide indexed symbols for include-fixer suggestions.
- GMock matchers such as `Diag`, `Fix`, `withFix`, `withNote`, `diagName`, `diagSource`, `diagSeverity`, and `equalToLSPDiag`.

## Control Flow
The suite starts with generic diagnostic range and fix-it checks, including macro arguments, zero-width insertions, multi-line typos, `-Wswitch`, flags that differ between C and C++, and preamble include failures. It then covers clang-tidy diagnostics: deduplication, emitted ranges, notes, fix messages, suppression comments, warning-as-error behavior, system macros, warnings enabled through clang-tidy extra args, self-contained fixes, formatting of fixes, and no-crash cases involving preprocessor interaction. Preamble and parser edge cases cover recursive includes, pragma handling, macros, system headers, MS assembly, `-verify`, and ignored backend file-list flags. The LSP conversion tests build a synthetic `Diag` with notes, tags, fixes, opaque data, and related information options. Include-fixer tests build an in-memory index and check missing include suggestions for incomplete types/enums, typos, namespace aliases, multiple matching symbols, cached requests, C implicit functions, and header names embedded in diagnostics. Header diagnostic tests ensure errors from direct/transitive includes are surfaced on include lines with notes and limits, while non-written sources and non-error diagnostics are filtered. Later tests validate diagnostic tags, clang-tidy severity under `-Werror`, include-cleaner unused include diagnostics and suppression, fix-its originating from headers, header-specific unused-function behavior, and category suppression boundaries.

## Dependencies
The file includes clangd diagnostics, config, protocol, feature module, parsed AST, test filesystem, test index, tidy provider, memory index, symbol/ref/relation headers, context/path helpers, Clang diagnostic/AST headers, LLVM JSON and target initialization helpers, and GTest/GMock. It conditionally tolerates builds without linked clang-tidy checks through `ifTidyChecks()`.

## Integration Points
Diagnostics sit between Clang parsing, clang-tidy, include cleaner, include fixer, clangd configuration, and LSP publication. This suite documents how diagnostics are ranged, named, sourced, fixed, filtered, tagged, converted to LSP, and augmented with index-driven include suggestions.

## Risks
Many expectations depend on exact Clang diagnostic wording, diagnostic IDs, and fix-it ranges, which can change with Clang updates. clang-tidy availability changes expected output through `CLANGD_TIDY_CHECKS`. Include-fixer behavior depends on symbol index metadata and scope resolution. Header diagnostics are sensitive to macro expansion and written-location mapping. Suppression by diagnostic name/category must avoid suppressing subcategories accidentally.

## Test/Build Signals
Passing this file's `DiagnosticsTest`, `DiagnosticTest`, `IncludeFixerTest`, `DiagsInHeaders`, `IgnoreDiags`, `ToLSPDiag`, `ParsedASTTest`, `Preamble`, `Diagnostics`, and `ClangdTest` cases is a broad signal that clangd's diagnostic pipeline works end to end. Failures often identify changed Clang wording, clang-tidy configuration drift, source-location regressions, or index/include-fixer behavior changes.
