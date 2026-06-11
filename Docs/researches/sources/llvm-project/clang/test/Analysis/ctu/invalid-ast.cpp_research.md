# Research: sources/llvm-project/clang/test/Analysis/ctu/invalid-ast.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/invalid-ast.cpp`
CTU failure-path test for an invalid precompiled AST file. It intentionally points the index to an empty `.ast`, expects stderr to mention failure to load, and checks the user-facing call-site error on `external()`.
