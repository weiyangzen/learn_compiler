# Research: sources/llvm-project/clang/test/CodeGen/gcc_struct.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/gcc_struct.c`
Purpose: positive counterpart to the MSVC TODO files, checking `gcc_struct` layout on GNU-like targets and under `#pragma ms_struct`. Symbols are anonymous structs `t1` and `t2` with bit-fields, guarded by `_Static_assert(sizeof(...) == 4)`. Dependencies are target triples, bit-field layout rules, and interaction between `gcc_struct` and `ms_struct`. Integration role is ABI layout correctness; risk is pragma/attribute precedence breaking size guarantees.
