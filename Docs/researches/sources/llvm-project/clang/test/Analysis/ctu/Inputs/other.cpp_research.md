# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/other.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/other.cpp`
Main imported C++ TU for CTU tests. It exports namespace/class/member/static/virtual functions, chained imports through `h_chain`, anonymous-struct usage, macro-triggered diagnostics, many imported constant-variable forms, default-parameter context, and a delegating constructor. Integration role: this is the feature matrix backing `ctu/main.cpp` and related on-demand tests.
