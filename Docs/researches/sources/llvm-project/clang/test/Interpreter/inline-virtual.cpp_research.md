# Research: sources/llvm-project/clang/test/Interpreter/inline-virtual.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/inline-virtual.cpp`
Purpose: regression test for inline out-of-line virtual destructor definitions across partial translation units. Important symbols: `A`, inline `A::~A()`, heap object `a1`, global `a2`. Integration: validates vtable/destructor codegen and cleanup in REPL execution. Risks/study: notes ASan flakiness and RTTI-related Windows issues; core bug was crash on delete.
