# Research: sources/llvm-project/clang/test/DebugInfo/Generic/atomic.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/atomic.c`
Checks `_Atomic const int` debug info nesting order: global variable type should be `const(atomic(int))`. It is a scalar-type composition test for C11 atomics.
