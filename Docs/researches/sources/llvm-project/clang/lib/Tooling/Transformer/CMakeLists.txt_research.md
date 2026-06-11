# Research: sources/llvm-project/clang/lib/Tooling/Transformer/CMakeLists.txt

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/CMakeLists.txt`
- Purpose: build definition for the `clangTransformer` library.
- Important configuration: sources are `Parsing.cpp`, `RangeSelector.cpp`, `RewriteRule.cpp`, `SourceCode.cpp`, `SourceCodeBuilders.cpp`, `Stencil.cpp`, `Transformer.cpp`.
- Link dependencies: `clangAST`, `clangASTMatchers`, `clangBasic`, `clangLex`, `clangToolingCore`, `clangToolingRefactoring`; LLVM components include `FrontendOpenMP` and `Support`.
- Build integration: `DEPENDS omp_gen` again ties the target to generated OpenMP artifacts.
- Study notes: compared with `clangToolingSyntax`, this target sits higher in the stack and links the refactoring library.
