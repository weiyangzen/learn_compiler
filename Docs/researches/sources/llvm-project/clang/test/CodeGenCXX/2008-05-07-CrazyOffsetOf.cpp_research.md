# Research: sources/llvm-project/clang/test/CodeGenCXX/2008-05-07-CrazyOffsetOf.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2008-05-07-CrazyOffsetOf.cpp`
Constant-folding regression for nonzero-base-address `offsetof`-style math. `offset` should become `8`, confirming pointer arithmetic simplification independent of chosen base value.
