# Research: sources/llvm-project/clang/unittests/Lex/HeaderSearchTest.cpp

Source group: `group-006124-103b92240206`
Grouped report: `Docs/researches/groups/group-006124-103b92240206_research.md`

## `sources/llvm-project/clang/unittests/Lex/HeaderSearchTest.cpp`
- Purpose: tests header search path shortening, framework/header-map reverse lookup, framework lookup, and header file info merging.
- Important symbols: `HeaderSearchTest` fixture, helpers `addSearchDir`, `addFrameworkSearchDir`, `addHeaderMap`, `suggestPathToFileForDiagnostics`, `LookupFile`, `MarkFileModuleHeader`.
- Dependencies: `HeaderSearch`, `HeaderMap`, `FileManager`, `TargetInfo`, in-memory VFS, test header-map utilities.
- Integration role: covers both user-facing include spelling suggestions and internal header metadata state transitions.
- Risks/study notes: framework tests force angled include treatment even for non-system frameworks; `HeaderFileInfoMerge` encodes nuanced external-vs-local state transitions.
