# Research: sources/llvm-project/clang-tools-extra/clangd/SourceCode.h

## Purpose

`SourceCode.h` declares clangd's common source manipulation utilities. It is the public utility contract for converting positions/ranges, applying edits, formatting replacements, analyzing raw source text, locating tokens/macros, and classifying files.

## Important APIs/Data Structures

- `FileDigest` and `digest()`/`digestFile()` standardize short source-content hashes.
- `kCurrentOffsetEncoding` controls UTF-8/UTF-16/UTF-32 offset conversion for `lspLength()`, `positionToOffset()`, and related helpers.
- `Edit` and `FileEdits` package tooling replacements with the initial code used to compute them.
- `SpelledWord` describes a word around a source location, including likely-identifier status and links to spelled/expanded syntax tokens.
- `EligibleRegion` represents namespace insertion candidates for out-of-line definitions.
- `DefinedMacro` returns macro metadata plus a translated name location.
- The header declares many range, path, formatting, text-analysis, namespace, macro, header, and preamble-patch helper functions.

## Control Flow

Callers use the declared functions to move between LSP positions, byte offsets, Clang `SourceLocation`s, `SourceRange`s, and LSP `TextEdit`s. Edit workflows usually construct an `Edit`, optionally reformat it, validate whether it still applies to current contents, and serialize replacements as LSP edits. Text-analysis workflows tokenize or pseudo-parse raw code to collect identifiers, words, visible namespaces, eligible insertion points, and macro information.

## Dependencies

The header includes clangd protocol, context, thread-safe filesystem, Clang diagnostics/source/format/header-search/tooling/syntax APIs, LLVM string/error containers, and optional/string standard headers. It forward declares `SourceManager` in the outer `clang` namespace.

## Integration Points

This header is used broadly by clangd features that need coordinate conversion or lightweight source inspection. It also connects formatting, fix-it generation, macro lookup, preamble patch translation, and LSP document synchronization to one shared set of helpers.

## Risks

Because the header is widely included, API changes have broad blast radius. Callers must respect invariants such as half-open ranges, main-file locations, valid source ranges, and context-selected offset encoding. Some utilities are intentionally heuristic and should not be treated as full C++ parsing results.

## Test/Build Signals

Build signals include the implementation in `SourceCode.cpp` and many clangd users. Unit coverage is indicated by `SourceCodeTests.cpp`. Compatibility signals include valid replacement-to-edit conversion, successful incremental change application, stable UTF offset behavior, and no regressions in namespace/macro/header helpers used by higher-level clangd features.
