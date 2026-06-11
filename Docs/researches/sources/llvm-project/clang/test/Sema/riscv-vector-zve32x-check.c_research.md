# Research: sources/llvm-project/clang/test/Sema/riscv-vector-zve32x-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-vector-zve32x-check.c`
Checks that core RVV integer and mask builtins types themselves require `zve32x`. Every use of `__rvv_int{8,16,32}*` and `__rvv_bool*` is expected to fail without that extension. Integration role is builtin-type availability gating.
