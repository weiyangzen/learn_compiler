# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-init.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-init.c`
Purpose: runtime verification that `ms_struct` zero-width-field layouts also initialize and mutate correctly. `main` checks sizes and field values of `t1`, `t2`, and `t3`, calling `abort` on mismatch. Integration role is end-to-end layout plus initializer semantics; risk is initializer offset bugs not visible from IR type shape alone.
