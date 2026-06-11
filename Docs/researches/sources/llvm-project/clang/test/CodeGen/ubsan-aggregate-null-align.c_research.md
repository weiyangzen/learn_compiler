# Research: sources/llvm-project/clang/test/CodeGen/ubsan-aggregate-null-align.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-aggregate-null-align.c`
Purpose: checks UBSan null/alignment/array-bounds instrumentation around aggregate loads and stores in both C and C++. Symbols `AGG`, `test_lhs_*`, `test_rhs_*`, `test_init_*`, `test_oob_*`, and `test_cxx_*` verify handler placement around `memcpy`; the risk is C and C++ taking different code paths, especially for LHS assignment.
