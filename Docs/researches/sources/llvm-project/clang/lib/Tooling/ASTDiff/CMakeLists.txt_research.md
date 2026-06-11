# Research: sources/llvm-project/clang/lib/Tooling/ASTDiff/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/ASTDiff/CMakeLists.txt`
Purpose: builds `clangToolingASTDiff`. Important configuration: source `ASTDiff.cpp`, links `clangBasic`, `clangAST`, `clangLex`, depends on `omp_gen`, and pulls LLVM `Support`. Integration role: packages AST diffing as a distinct tooling library. Study notes: the limited link set reflects that ASTDiff is largely self-contained over AST/basic/lex primitives.
