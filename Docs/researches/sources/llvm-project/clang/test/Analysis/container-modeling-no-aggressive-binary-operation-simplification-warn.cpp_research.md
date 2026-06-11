# Research: sources/llvm-project/clang/test/Analysis/container-modeling-no-aggressive-binary-operation-simplification-warn.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/container-modeling-no-aggressive-binary-operation-simplification-warn.cpp`
Configuration guard test for `alpha.cplusplus.ContainerModeling`. It intentionally enables the checker with `aggressive-binary-operation-simplification=false` and expects the option-compatibility error. Study note: this is a checker enablement contract, not a modeling test.
