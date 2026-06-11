# Research: sources/llvm-project/clang/test/PCH/cxx0x-delegating-ctors.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx0x-delegating-ctors.cpp`
Purpose: ensures delegating-constructor cycle detection survives PCH. Important symbols are `foo(int):foo()`, `foo(bool):foo('c')`, `foo(char):foo(true)`, and out-of-line `foo::foo():foo(1)` forming the cycle. Dependencies/integration: constructor delegation graph serialization and diagnostic notes. Risk/study note: cycle reporting requires preserved source edges, not just “invalid” bits.
