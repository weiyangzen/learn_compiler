# Research: sources/llvm-project/clang/include/clang/InstallAPI/Context.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/Context.h`
- Purpose: shared mutable context object for InstallAPI parsing/verification/output generation.
- Important symbols/configuration: `InstallAPIContext` holds binary attrs (`BA`), reexports, input headers, active language/header type, active `FrontendRecordsSlice`, `FileManager`, `DiagnosticsEngine`, optional `DylibVerifier`, output location, and target file type; helper methods track known headers and visited files.
- Dependencies/integration/risk/study notes: this is the state bundle passed through InstallAPI frontend traversal. `findLibrary()` is an extra lookup utility for resolving system frameworks/dylibs across search paths.
