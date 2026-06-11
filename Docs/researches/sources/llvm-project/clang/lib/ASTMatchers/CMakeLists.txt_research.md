# Research: sources/llvm-project/clang/lib/ASTMatchers/CMakeLists.txt

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/CMakeLists.txt`
- Purpose: builds the core `clangASTMatchers` library.
- Important configuration:
  - Adds subdirectory `Dynamic`, so dynamic matcher support is built as a sibling component.
  - `LLVM_LINK_COMPONENTS`: `FrontendOpenMP`, `Support`.
  - `add_clang_library(clangASTMatchers ...)` compiles `ASTMatchFinder.cpp`, `ASTMatchersInternal.cpp`, `LowLevelHelpers.cpp`.
  - Links against `clangAST`, `clangBasic`, `clangLex`.
  - Declares generated/config deps: `omp_gen`, `ClangDriverOptions`.
- Integration role:
  - This is the build root for the matcher runtime used by Clang tooling and any consumer of AST matcher APIs.
- Risks/study notes:
  - OpenMP is a hard build-time dependency even though only some matcher paths need it.
  - `Dynamic` is separated into its own library, so static matcher code should not depend upward on dynamic parser/registry code.
