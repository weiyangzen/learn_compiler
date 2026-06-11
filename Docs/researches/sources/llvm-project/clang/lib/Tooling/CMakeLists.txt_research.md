# Research: sources/llvm-project/clang/lib/Tooling/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/CMakeLists.txt`
Purpose: builds the main `clangTooling` library and its subcomponents. Important configuration: adds subdirectories `Core`, `Inclusions`, `Refactoring`, `ASTDiff`, `Syntax`, `Transformer`; main library sources include execution, compilation database, refactoring, and tooling entrypoints, with links to many Clang frontend/driver/format/dependency-scanning libs and `${LLVM_PTHREAD_LIB}`. Integration role: top-level build aggregation for Clang tooling. Study notes: `ClangDriverOptions` and `omp_gen` are explicit dependencies, reflecting generated option/OpenMP artifacts needed by tooling code.
