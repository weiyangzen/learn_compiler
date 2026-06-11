# Research: sources/llvm-project/clang/lib/Tooling/ExpandResponseFilesCompilationDatabase.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/ExpandResponseFilesCompilationDatabase.cpp`
Wraps an existing `CompilationDatabase` so every returned `CompileCommand` has `@response` files expanded. The main symbol is `ExpandResponseFilesDatabase`, which delegates all file enumeration and rewrites command lines in `expand()` using `tooling::addExpandedResponseFiles`; tokenizer choice is platform-specific (`TokenizeWindowsCommandLine` vs `TokenizeGNUCommandLine`) based on process triple. It integrates as a transparent adapter around another database plus a VFS for reading response files. Risk is that behavior follows host-platform tokenization rather than necessarily target/build-system intent, so cross-platform command databases may be normalized differently.
