# Research: sources/llvm-project/clang/test/Analysis/llvm-conventions.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/llvm-conventions.cpp`
- Purpose: tests `alpha.llvm.Conventions` checker on LLVM/Clang-specific API and AST conventions.
- Key configuration: C++14, `core,alpha.llvm.Conventions`.
- Important symbols: large forward-declared `llvm::StringRef` API surface; Clang AST-like structs `Type` and `Decl`; tests around binding temporary `std::string` to `StringRef`.
- Dependencies: simulated C++ headers plus local forward declarations of LLVM/Clang types.
- Integration role: ensures the checker warns about heap-allocating fields inside AST node classes and documents planned `StringRef` lifetime checks with `TODO` comments.
- Risks/study notes: temporary-to-`StringRef` cases currently do not warn, so this file mixes active assertions and known missing diagnostics.
