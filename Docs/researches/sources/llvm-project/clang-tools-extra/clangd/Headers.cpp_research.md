# Research: sources/llvm-project/clang-tools-extra/clangd/Headers.cpp

## Purpose
This file implements clangd's include-structure collection and include insertion helpers. It records includes seen by the preprocessor, builds a transitive include graph, converts symbol include metadata into insertable headers, and computes text edits for adding includes.

## Important APIs/data structures
- `IncludeStructure::RecordHeaders` is a `PPCallbacks` implementation that records main-file inclusions and include graph edges.
- `isLiteralInclude()`, `HeaderFile::valid()`, `toHeaderFile()`, and `getRankedIncludes()` normalize symbol include data into usable header candidates.
- `IncludeStructure::collect()` installs callbacks and records canonical header search paths.
- `getID()` and `getOrCreateID()` map `FileEntry`/`UniqueID` values to stable `HeaderID`s, reserving 0 for the main file.
- `includeDepth()` performs BFS over `IncludeChildren` to compute minimum transitive include depth.
- `IncludeInserter` tracks existing includes, decides whether insertion is needed, calculates spellings via `HeaderSearch`, and delegates replacement calculation to `tooling::HeaderIncludes`.

## Control flow
During preprocessing, `RecordHeaders::InclusionDirective()` records main-file include spelling, resolved canonical path, offset/line, file kind, directive kind, optional header ID, and stdlib header mapping. For every resolved include, it also records an include graph edge from the including file to the included file. `FileChanged()` tracks when the built-in file is on the include stack so preamble patch locations can be translated back to main-file coordinates.

For insertions, callers create an `IncludeInserter`, add existing `Inclusion`s, call `shouldInsertInclude()` to avoid duplicates/self-includes, compute a preferred spelling with `calculateIncludePath()`, and finally call `insert()` to produce a `TextEdit`.

## Dependencies
The implementation depends on clang preprocessor callbacks, `CompilerInstance`, `SourceManager`, `HeaderSearch`, `DirectoryLookup`, clang tooling include insertion/analysis utilities, clangd source/path/preamble helpers, URI handling, standard library header modeling, and LLVM path/string containers.

## Integration points
`IncludeStructure` is populated during preamble and main-file parsing and is consumed by include cleaner, hover include providers, include fixer, diagnostics, and indexing. `IncludeInserter` is the common insertion engine for include-fix diagnostics and missing-include diagnostics. `StdlibHeaders` connects written standard library includes to include-cleaner/stdlib analysis.

## Risks
Stable file identity is difficult across preamble reuse, VFS layers, and main-file content changes; the code reserves main-file ID 0 and otherwise relies on `UniqueID`. Canonical path resolution can fail, producing empty resolved paths. Header path shortening may return no result if the file remains absolute, and filter conflicts between quoted/angled regexes fall back to header-search defaults. Files without `HeaderSearchInfo` can only reliably insert verbatim headers.

## Test/build signals
Tests should cover main-file include collection, preamble patch location translation, include graph edges, duplicate spelling lookup, include depth through cycles, stdlib include recording, `toHeaderFile()` URI/verbatim handling, angled/quoted filter behavior, and `IncludeInserter` duplicate/self-include decisions. Build signals follow clang preprocessor callback signature changes and tooling include insertion APIs.
