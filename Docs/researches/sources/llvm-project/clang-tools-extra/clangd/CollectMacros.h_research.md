# Research: sources/llvm-project/clang-tools-extra/clangd/CollectMacros.h

## Purpose
This header defines the data structures and preprocessor callback interfaces used to collect main-file macro and pragma-mark information during clangd parsing.

## Important APIs and Data Structures
`MacroOccurrence` stores start/end offsets, definition status, and whether the occurrence appears in a conditional directive, with conversion helpers to clang source ranges and LSP ranges. `MainFileMacros` stores macro names, `MacroRefs` keyed by `SymbolID`, `UnknownMacros`, and skipped inactive ranges. `CollectMainFileMacros` subclasses `PPCallbacks` and declares callbacks for file changes, definitions, expansions, undefinitions, conditionals, `defined`, skipped ranges, and `doneParse()`. `PragmaMark` stores an LSP range and trivia, and `collectPragmaMarksCallback()` constructs a callback to fill a pragma-mark vector.

## Control Flow
Parser setup creates `CollectMainFileMacros` with a `Preprocessor` and output `MainFileMacros`, then clang invokes callbacks as it lexes the file. Callers invoke `doneParse()` after AST build completion to stop recording. Pragma collection follows the same preprocessor callback attachment pattern through a separately created callback object.

## Dependencies
The header depends on clang source locations, `PPCallbacks`, `Preprocessor`, clangd protocol/source-code helpers, and `SymbolID`. LLVM `DenseMap` and string containers hold collected state.

## Integration Points
The data model is shared by preamble building, parsed AST construction, semantic highlighting, and any feature that needs main-file macro ranges. The callback class is directly registered with clang's preprocessor by those parsing layers.

## Risks
`MacroOccurrence` stores raw offsets, so consumers must convert with the same main-file `SourceManager` used for the parsed contents. `UnknownMacros` is necessary for undefined or otherwise ID-less occurrences; clients that only read `MacroRefs` will miss them. `doneParse()` is a required lifecycle call when clang-tidy or other consumers may use the preprocessor after normal parsing.

## Test and Build Signals
Compile-time signals verify compatibility with `PPCallbacks`. Behavioral tests should assert collected offsets/ranges, symbol-ID grouping, unknown macro handling, conditional flags, skipped ranges, and that post-parse callbacks do not pollute main-file macro data.
