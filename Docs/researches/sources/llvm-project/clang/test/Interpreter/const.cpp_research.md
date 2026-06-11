# Research: sources/llvm-project/clang/test/Interpreter/const.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/const.cpp`
Purpose: regression test that a global `const` object in the REPL is constructed exactly once and destructed exactly once. Important symbols: `A`, `const A a(1)`, `f()`, and destructor logging. Integration: validates lifetime management across interactive execution and shutdown. Risks/study: file notes platform/ASan flakiness; the key invariant is no duplicate construction.
