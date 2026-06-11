# Research: sources/llvm-project/clang/test/CodeGen/Nontemporal.cpp

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Nontemporal.cpp`
Purpose: frontend IR test for `__builtin_nontemporal_load/store`; important symbols are scalar, vector, and `_Bool` globals plus `test_all_sizes` and `test_alignment`, checking `!nontemporal` metadata and preserved alignment even for casted misaligned accesses (`align 1` from `x.c`); integration role is fixing builtin lowering across many data widths; risk/study note: it validates metadata attachment, not backend selection of non-temporal machine instructions.
