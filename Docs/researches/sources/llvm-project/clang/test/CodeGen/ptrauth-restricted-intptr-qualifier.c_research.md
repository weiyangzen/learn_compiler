# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-restricted-intptr-qualifier.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-restricted-intptr-qualifier.c`
Purpose: extends ptrauth qualifiers to integer pointer-sized storage (`__INTPTR_TYPE__` / `__UINTPTR_TYPE__`), checking initialization, reads, writes, struct fields, arrays, and resigning across differently discriminated slots. Important symbols are globals `g1`, `g2`, `g3`, `ga`, structs `A`, `B`, globals `gs1`, `gs2`, and functions `test_read_globals`, `test_write_globals`, `test_set_*`, `test_get_*`, `test_resign`, `other_test`; dependencies are integer-based `llvm.ptrauth.auth/sign/blend` lowering. Integration role: protects a less common but ABI-relevant extension where signed pointers are stored as integers rather than pointer-typed fields; risk is high due to mixed integer/pointer semantics.
