# Research: sources/llvm-project/clang/include/clang/InstallAPI/Library.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/Library.h`
- Purpose: container for a discovered library/framework and its headers/subframeworks/versions.
- Important symbols: `Library(StringRef Directory)`, `getFrameworkNameFromInstallName()`, `getName()`, `getPath()`, `addHeaderFile()`, and `empty()`.
- Dependencies/integration/risk/study notes: mostly data owned/filled by `DirectoryScanner`. Private members reveal the model supports unwrapped dylibs, nested subframeworks, and versioned frameworks.
