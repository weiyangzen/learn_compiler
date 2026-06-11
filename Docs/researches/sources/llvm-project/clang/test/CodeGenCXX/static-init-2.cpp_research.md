# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-2.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-2.cpp`
Regression that `int y = x() & 0;` must not crash constant-expression emission just because the value is foldable while the initializer has side effects. The study point is that constant-value availability and constant-emission legality are separate decisions.
