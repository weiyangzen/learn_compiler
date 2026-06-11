# Research: sources/llvm-project/clang/include/clang/InstallAPI/DirectoryScanner.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/DirectoryScanner.h`
- Purpose: filesystem scanner that discovers frameworks/dylibs and associated headers for InstallAPI input.
- Important symbols/configuration: `ScanMode` (`ScanFrameworks`, `ScanDylibs`), `scan()`, `takeLibraries()`, `getHeaders()`, plus private helpers for framework versions, subframeworks, headers, and “unwrapped” libraries.
- Dependencies/integration/risk/study notes: depends on `FileManager` and `Library`/`HeaderFile` models. This is discovery logic at the boundary between filesystem layout conventions and InstallAPI semantic inputs.
