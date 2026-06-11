# Research: sources/llvm-project/clang/test/CodeCompletion/crash-func-decl.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/crash-func-decl.cpp`
Recovery test for completion inside a broken function parameter type (`BB`). The test expects a normal type completion (`char`) rather than a crash, so it documents recovery behavior in `PCC_RecoveryInFunction`-like contexts.
