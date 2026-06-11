# Research: sources/llvm-project/clang/lib/ASTMatchers/Dynamic/CMakeLists.txt

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/Dynamic/CMakeLists.txt`
- Purpose: builds the dynamic matcher library `clangDynamicASTMatchers`.
- Important configuration:
  - Sources: `Diagnostics.cpp`, `Marshallers.cpp`, `Parser.cpp`, `Registry.cpp`, `VariantValue.cpp`.
  - Links against `clangAST`, `clangASTMatchers`, `clangBasic`.
  - Uses `LLVM_LINK_COMPONENTS` `FrontendOpenMP` and `Support`.
  - Depends on `omp_gen` and `ClangDriverOptions`.
- Integration role:
  - This layer sits on top of `clangASTMatchers` and provides runtime parsing, registry lookup, and dynamic matcher value handling.
- Risks/study notes:
  - Because it links the core matcher library, dependency direction matters: dynamic parsing depends on matcher runtime definitions, not vice versa.
