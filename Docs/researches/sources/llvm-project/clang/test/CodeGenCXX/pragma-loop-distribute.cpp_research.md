# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-distribute.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-distribute.cpp`
Single-feature test that `#pragma clang loop distribute(enable)` adds only `llvm.loop.distribute.enable` to the targeted loop and does not leak to the next one. Risk is pragma scope bleed or wrong metadata attachment.
