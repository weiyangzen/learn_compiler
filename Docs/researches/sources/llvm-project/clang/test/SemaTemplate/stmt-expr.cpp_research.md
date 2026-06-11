# Research: sources/llvm-project/clang/test/SemaTemplate/stmt-expr.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/stmt-expr.cpp`
Tests statement expressions (`({ ... })`) combined with pack expansion. `f1` and `f2` intentionally misuse unexpanded packs or attempt expansion across statement expressions, while `f3` shows a valid expansion inside a lambda compound statement. Integration role is GNU extension interaction with template pack expansion and recovery quality.
