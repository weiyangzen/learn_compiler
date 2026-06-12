# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/IncludeCleanerCheck.cpp

## Purpose
Implements `misc-include-cleaner`, reporting unused includes and missing direct includes for the main file of a translation unit.

## Important APIs/Data Structures
The check uses `include_cleaner::RecordedPP`, `PragmaIncludes`, `walkUsed`, `SymbolReference`, and `Header`. `MissingIncludeInfo` pairs a symbol reference with the provider header. Options include `IgnoreHeaders`, `DeduplicateFindings`, `UnusedIncludes`, and `MissingIncludes`; ignore regexes are normalized to suffix-match by appending `$` when needed.

## Control Flow
The constructor validates ignore regexes and warns if both analyses are disabled. `registerMatchers` binds the translation unit. `registerPPCallbacks` records preprocessor includes and pragma include mappings. `check` collects main-file declarations, walks used symbols/macros, marks satisfying includes, accumulates missing providers, computes unused includes while respecting resource-dir, pragma keep, private/public mappings, standard headers, and ignore rules, then emits removal or insertion fix-its using formatting include style.

## Dependencies
Depends on clang-include-cleaner, clang format include insertion APIs, clang tooling header utilities, AST matchers, preprocessor recording, LLVM regex/string containers, and clang-tidy diagnostics.

## Integration Points
Registered as `misc-include-cleaner`; integrates with clangd include-cleaner semantics, `areDiagsSelfContained`, current main file, and clang-tidy option storage.

## Risks
Header spelling, private-to-public mappings, disabled preprocessor regions, symlinks, resource directory handling, and deduplication can affect accuracy. Missing include fix-its depend on format style resolution.

## Test/Build Signals
Tests should cover unused removal, missing insertion, ignore regexes, pragma keep/export/public mappings, standard headers, resource headers, deduplication modes, C versus C++ standard header spelling, and ObjC language gating.
