# Research: sources/llvm-project/clang/test/Layout/aix-Wpacked-expecting-diagnostics.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-Wpacked-expecting-diagnostics.cpp`
Purpose: AIX record-layout dump test for a packed derived class where layout still follows AIX expectations without extra diagnostics. Important symbols: `A`, `B`, packed `C : B, A`, and `alignas(4)` member. Integration: checks `-Wpacked` plus layout dumping on 32/64-bit AIX. Risk/study: main value is exact field/base offsets and final alignment.
