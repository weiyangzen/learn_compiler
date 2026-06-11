# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-2.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-2.c`
Purpose: more exhaustive `__ms_struct__` layout and initializer tests. `struct_0`-`struct_9` combine doubles, mixed-width bitfields, and zero-width fields, with globals initialized and sizes asserted. Integration role is both layout and constant packing; risk is mixed-type storage grouping drift.
