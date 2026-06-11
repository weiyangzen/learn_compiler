# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-2.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-pack-2.cpp`
Tests `#pragma pack(push, 2)` on a derived class so `BAR : FOO` gets the expected packed LLVM type. The ABI risk is inheritance layout changes under pack-stack manipulation.
