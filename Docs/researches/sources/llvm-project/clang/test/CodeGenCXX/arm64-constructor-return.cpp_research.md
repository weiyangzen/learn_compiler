# Research: sources/llvm-project/clang/test/CodeGenCXX/arm64-constructor-return.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-constructor-return.cpp`
- Purpose: Confirms arm64 Darwin constructors follow the “return `this`” ABI pattern.
- Key points: `S::S()` initializes `iField`, and checks require `_ZN1SC1Ev` to return the incoming `this` after delegating to `_ZN1SC2Ev`. Study note: concise wrapper/base constructor ABI test.
