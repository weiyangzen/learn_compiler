# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-3.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-3.cpp`
Packed-layout regression with virtual inheritance: `Derived_2 : Derived_1` under `#pragma pack(1)` must preserve the split base layout shown in `%struct.Derived_1.base`. Study this around record layout and virtual base storage.
