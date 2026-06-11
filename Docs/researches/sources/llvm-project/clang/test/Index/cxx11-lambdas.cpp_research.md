# Research: sources/llvm-project/clang/test/Index/cxx11-lambdas.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/cxx11-lambdas.cpp`
Purpose: source-load and local-symbol indexing test for C++11 lambda captures and parameters. Integration/risk: it checks lambda AST nodes, capture references, typedef references, and local symbol USRs under `CINDEXTEST_INDEXLOCALSYMBOLS=1`, making it a primary indexing contract for lambda-local entities.
