# Research: sources/llvm-project/clang/lib/Tooling/Core/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/Core/CMakeLists.txt`
Purpose: builds `clangToolingCore`. Important configuration: sources `Diagnostic.cpp` and `Replacement.cpp`, links `clangBasic`, `clangLex`, `clangRewrite`, and LLVM `support`. Integration role: low-level reusable tooling primitives consumed by higher-level tooling libraries. Study notes: this target isolates diagnostics/replacements from the heavier `clangTooling` library.
