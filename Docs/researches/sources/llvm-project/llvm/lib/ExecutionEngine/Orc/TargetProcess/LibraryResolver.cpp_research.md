# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/LibraryResolver.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/LibraryResolver.cpp`
Purpose: scans/resolves unresolved symbols to candidate shared libraries using cached library metadata and configurable search policy. Important symbols are `LibraryResolutionDriver`, `LibraryResolver::searchSymbolsInLibraries`, `resolveSymbolsInLibrary`, `SymbolEnumerator`, ELF `.gnu.hash` bloom prefiltering via `MayExistInElfObjectFile`, and policy-driven iteration over `LibState`/`PathType`. Dependencies include `LibraryScanner`, object-file format readers, `djbHash`, filter builders, and internal query/cursor/cache abstractions. Risks/study notes: candidate matching currently uses linear `find`, Mach-O symbol enumeration is effectively unimplemented, and symbol resolution quality depends heavily on library scanning/filter construction behavior elsewhere.
