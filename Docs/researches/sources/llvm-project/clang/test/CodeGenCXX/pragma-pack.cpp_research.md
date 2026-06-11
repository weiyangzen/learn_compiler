# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-pack.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack.cpp`
Checks a packed virtual-inheritance class `Sub : virtual Base` has the expected LLVM layout and `sizeof(Sub) == 13`. This is an ABI-facing record-layout test on i686 Darwin.
