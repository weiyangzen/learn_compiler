# Research: sources/llvm-project/clang-tools-extra/clangd/SourceCode.cpp

## Purpose

`SourceCode.cpp` implements clangd's source text utility layer. It converts between LSP positions and byte offsets, normalizes Clang source ranges across macros/includes, applies text changes, formats replacements, extracts lightweight lexical information, reasons about namespaces, identifies words/macros near source locations, and provides file/path/header helpers.

## Important APIs/Data Structures

- Offset APIs: `lspLength()`, `positionToOffset()`, `offsetToPosition()`, `sourceLocToPosition()`, `sourceLocationInMainFile()`, and `offsetToClangLineColumn()`.
- Range APIs: `isSpelledInSource()`, `includeHashLoc()`, `toHalfOpenFileRange()`, `isValidFileRange()`, `toSourceCode()`, `halfOpenToRange()`, and `unionRanges()`.
- Edit/format APIs: `replacementToEdit()`, `replacementsToEdits()`, `toTextEdit()`, `cleanupAndFormat()`, `Edit::{apply,asTextEdits,canApplyTo}()`, `reformatEdit()`, and `applyChange()`.
- Text analysis APIs: `collectIdentifiers()`, `collectIdentifierRanges()`, `collectWords()`, `SpelledWord::touching()`, `locateMacroAt()`, `visibleNamespaces()`, `getEligiblePoints()`, and `getNamespaceAtPosition()`.
- File helpers: `digest()`, `digestFile()`, `getCanonicalPath()`, `getFormatStyleForFile()`, `isHeaderFile()`, `isProtoFile()`, `translatePreamblePatchLocation()`, and `rangeTillEOL()`.

## Control Flow

Position conversion uses `kCurrentOffsetEncoding` from `Context`, defaulting to UTF-16, and scans UTF-8 codepoints to measure UTF-8/UTF-16/UTF-32 units. Source range normalization walks macro spelling and expansion stacks, rewinds include locations to `#`, unions token ranges, and converts closed token ranges to half-open file ranges. Text edits are translated from tooling replacements or LSP incremental changes into byte offsets, with validation of `rangeLength` and a final-newline recovery heuristic for buggy editor coordinates.

Lexical helpers create a temporary `SourceManagerForFile`, tokenize content, and collect identifiers or ranges. Namespace helpers pseudo-parse namespace and using-directive events, then compute visible namespaces or insertion points. `SpelledWord::touching()` first consults spelled/expanded tokens, then falls back to ASCII identifier substrings inside comments or other tokens. `locateMacroAt()` handles ordinary macro references plus edge cases at `#define` and `#undef`.

## Dependencies

The file depends on clangd protocol, preamble, context, logging, fuzzy matching character roles, thread-safe filesystem, Clang `SourceManager`, lexer/preprocessor, format, driver type detection, tooling replacements, syntax tokens, LLVM memory buffers, paths, line iterators, virtual filesystem, and xxhash.

## Integration Points

These utilities are shared by most clangd features that need source coordinates, including semantic highlighting, selection, diagnostics/fix-its, rename, code actions, formatting, hover/documentation lookup, macro handling, and namespace-aware definition insertion. `kCurrentOffsetEncoding` connects LSP client offset negotiation to all position conversions.

## Risks

Incorrect UTF unit conversion can desynchronize LSP edits and diagnostics, especially around astral characters or invalid UTF-8. Macro range normalization is subtle and can fail for token pasting, nested expansions, include stacks, and `>>` template tokens. `Edit::canApplyTo()` is deliberately conservative. Namespace parsing is heuristic and ignores many C++ constructs. `applyChange()` must reject stale client edits while still recovering from known EOF newline ambiguity.

## Test/Build Signals

Build signals include `SourceCode.cpp` in clangd's CMake source list. Unit coverage is indicated by `SourceCodeTests.cpp`, with visible tests around `positionToOffset()` and `applyChange()`. Good runtime signals include consistent UTF offset round-trips, successful fix-it conversion, range validation across macros, safe incremental document updates, stable namespace insertion points, and correct header/protobuf detection.
