# Research: sources/llvm-project/clang/test/CodeCompletion/enum-switch-case.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/enum-switch-case.c`
C-mode switch-case completion test. In a switch over `enum Color`, already-used cases are suppressed from the primary completion location; in an unrelated `unsigned` switch, normal symbols and enum constants coexist, showing context-sensitive but not over-constrained behavior.
