# Research: sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-except.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-except.cpp`
Purpose: checks `-fextend-variable-liveness` emits `llvm.fake.use` in EH regions, including catch blocks. `foo`, `bar`, and catch locals `l/m` validate placement/order; study note is fake uses should reflect lexical scope boundaries even through exceptions.
