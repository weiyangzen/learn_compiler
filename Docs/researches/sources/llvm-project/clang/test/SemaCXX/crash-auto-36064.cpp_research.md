# Research: sources/llvm-project/clang/test/SemaCXX/crash-auto-36064.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-auto-36064.cpp`
Purpose: recovery test for invalid `auto` static data member initialization combined with later `decltype(c)` use. The file expects both “expected expression” and “deduced type requires an initializer” before a follow-on parse error in the `decltype` line. Integration role is auto-deduction failure recovery.
