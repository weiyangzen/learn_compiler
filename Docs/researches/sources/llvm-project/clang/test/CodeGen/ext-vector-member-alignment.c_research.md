# Research: sources/llvm-project/clang/test/CodeGen/ext-vector-member-alignment.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-vector-member-alignment.c`
Purpose: verifies packed/aligned struct members holding ext vectors still use the requested alignment in loads/stores and element updates. Symbols `struct1`, `x`, `f`, `func`; integration role is vector aggregate ABI/layout correctness.
