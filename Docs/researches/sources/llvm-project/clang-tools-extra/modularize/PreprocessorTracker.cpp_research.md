# Research: sources/llvm-project/clang-tools-extra/modularize/PreprocessorTracker.cpp

## Purpose
Implements modularize preprocessor consistency tracking for macro expansions, `defined` expressions, conditional directives, and nested include directives inside language-linkage or namespace blocks.

## Important APIs/Data Structures
Defines `PreprocessorTrackerImpl`, `PreprocessorCallbacks`, `PPItemKey`, `HeaderInclusionPath`, `MacroExpansionTracker`, `MacroExpansionInstance`, `ConditionalTracker`, and `ConditionalExpansionInstance`. Public behavior is exported through `PreprocessorTracker::create` and the virtual methods declared in the header.

## Control Flow
Each preprocessing session pushes the root header, registers `PreprocessorCallbacks`, tracks header entry/exit with `FileChanged`, records include directives, expands macro text in `MacroExpands`/`Defined`, and records condition values in `If`, `Elif`, `Ifdef`, and `Ifndef`. Reporting walks maps keyed by name/file/line/column and prints only entries with multiple distinct values.

## Dependencies
Uses Clang lexing APIs (`Preprocessor`, `PPCallbacks`, `MacroArgs`, `MacroInfo`, `SourceManager`) plus LLVM containers and streams. It also uses `ModularizeUtilities::getCanonicalPath` for block-check source path normalization.

## Integration Points
The implementation is the concrete tracker used by modularize. It feeds AST-level block checks through `checkForIncludesInBlock` and feeds command diagnostics through `reportInconsistentMacros` and `reportInconsistentConditionals`.

## Risks
Macro reconstruction is intentionally approximate for function-like macros passed as macro arguments. Header stack maintenance relies on `FileChanged` reason ordering, and duplicate include detection keys only file/line, so same-line unusual directives could be collapsed.

## Test/Build Signals
Compiled as part of modularize. Useful validation is lit coverage for macro inconsistency diagnostics, conditional diagnostics, and include-inside-block checks.
