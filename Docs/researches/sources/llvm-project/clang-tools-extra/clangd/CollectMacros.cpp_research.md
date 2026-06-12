# Research: sources/llvm-project/clang-tools-extra/clangd/CollectMacros.cpp

## Purpose
This file implements preprocessor callbacks that record macro definitions, macro references, conditional macro uses, skipped inactive ranges, and `#pragma mark` entries in the main file. The collected data feeds semantic features such as highlighting, preamble macro replay, and document symbols/structure.

## Important APIs and Data Structures
Implemented methods include `MacroOccurrence::toSourceRange()`, `MacroOccurrence::toRange()`, `CollectMainFileMacros::add()`, `FileChanged()`, `MacroDefined()`, `MacroExpands()`, `MacroUndefined()`, conditional directive callbacks, `Defined()`, `SourceRangeSkipped()`, and `collectPragmaMarksCallback()`. `CollectPragmaMarks` is an internal `PPCallbacks` subclass that captures `PragmaMark` events. `MainFileMacros` receives names, symbol-ID-keyed macro references, unknown macro occurrences, and skipped ranges.

## Control Flow
`FileChanged()` tracks whether the preprocessor is currently inside the main file. Each macro callback funnels through `add()`, which rejects non-main-file, invalid, or macro-expanded locations, records the macro name, computes half-open file offsets, and either stores the occurrence by `SymbolID` or in `UnknownMacros`. Conditional callbacks mark `InConditionalDirective=true`. `MacroDefined()` records the definition and scans the macro body tokens for identifiers that refer to existing macros, excluding macro parameters. `SourceRangeSkipped()` records inactive ranges only while in the main file. `CollectPragmaMarks::PragmaMark()` records a line-range plus trivia for main-file pragmas.

## Dependencies
The implementation depends on clang `PPCallbacks`, `Preprocessor`, `MacroInfo`, `MacroDefinition`, source locations, clang tooling syntax file ranges, and clangd helpers from `AST.h`, `SourceCode.h`, and `Protocol.h` for main-file checks and LSP ranges.

## Integration Points
Preamble and AST parsing code attach `CollectMainFileMacros` to the preprocessor to populate `PreambleData` and parsed AST macro state. Macro symbol IDs integrate with clangd indexing/highlighting features. `collectPragmaMarksCallback()` provides a second callback object for clients interested in `#pragma mark` structure.

## Risks
The callback stream is sensitive to preprocessor state. `doneParse()` exists because clang-tidy checks can trigger callbacks after parsing without normal `FileChanged()` sequencing. Macro body scanning may miss references that do not have `hadMacroDefinition()` set or may classify undefined macros as unknown. Offsets use spelling locations in the main file and reject macro IDs, so generated/macro-expanded uses are intentionally not recorded. The `#pragma mark` range is coarse and currently covers the whole line.

## Test and Build Signals
Tests should cover definitions, expansions, undef, `#ifdef`/`#ifndef`/`defined`/`#elifdef` uses, undefined macro references, inactive ranges, macro-body references excluding parameters, callbacks after `doneParse()`, and pragma marks. Build drift would likely appear if clang preprocessor callback signatures change.
