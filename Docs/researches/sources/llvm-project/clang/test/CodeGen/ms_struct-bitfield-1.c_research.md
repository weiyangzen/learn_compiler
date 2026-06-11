# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-1.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-1.c`
Purpose: size regression set for `__ms_struct__` and `#pragma ms_struct` with zero-width fields and mixed base types. `t1`-`t10` are guarded by negative-size static arrays. Integration role is record layout; risk is incorrect storage-unit resets from zero-width bitfields.
