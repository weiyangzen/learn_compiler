# Research: sources/llvm-project/clang/test/InterfaceStubs/constructor-using-shadow.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/constructor-using-shadow.cpp`
Purpose: AST coverage for inherited constructors (`using Base::Base`) during stub generation. Important symbols: `Base(int)` and `Derived`. Integration: expects empty symbol surface and no crash. Risk/study: exercises constructor-shadow handling only.
