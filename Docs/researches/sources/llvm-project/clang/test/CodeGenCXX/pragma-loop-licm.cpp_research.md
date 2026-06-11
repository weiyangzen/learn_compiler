# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-licm.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-licm.cpp`
Checks `#pragma clang loop licm(disable)` lowers to `!{!"llvm.licm.disable"}` on exactly one loop. It is a narrow front-end metadata emission regression.
