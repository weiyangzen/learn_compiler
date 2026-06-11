# Research: sources/llvm-project/clang/test/SemaCXX/align-x86.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/align-x86.cpp`
Purpose: similar x86 Darwin alignment test without ABI-compat override, distinguishing ABI alignment from preferred alignment. Important symbols are `check_alignment<T, ABI, Preferred>`, `packed_struct`, `complex_double`, and the `ALIGNED` macro showing typedef-position effects on array element size. Integration role is alignment semantics visible to Sema/AST; risks are typedef placement and packed-member alignment regressions.
