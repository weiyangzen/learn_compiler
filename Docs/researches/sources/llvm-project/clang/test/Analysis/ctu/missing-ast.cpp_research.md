# Research: sources/llvm-project/clang/test/Analysis/ctu/missing-ast.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/missing-ast.cpp`
Like `invalid-ast.cpp`, but the referenced AST file is simply missing. It verifies both stderr reporting from the loader and the surfaced “Failed to load external AST source” error at the call site.
