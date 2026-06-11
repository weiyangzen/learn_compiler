# Research: sources/llvm-project/clang/test/CodeGenCXX/2004-01-11-DynamicInitializedConstant.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2004-01-11-DynamicInitializedConstant.cpp`
Checks that `const int Y = X;` is not emitted as an LLVM constant because it depends on external `X`. The `CHECK-NOT: constant` guards dynamic initialization classification.
