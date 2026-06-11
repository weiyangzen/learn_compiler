# Research: sources/llvm-project/clang/test/Sema/empty1.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/empty1.c`
Itanium-ABI C test for empty structs/unions and zero-sized members, with `-Wc++-compat`. Symbols `emp_1`-`emp_9` and `func_1`-`func_10` check size-model warnings and pointer-subtraction UB on zero-sized types. ABI relevance is explicit: comments note Microsoft differs; study note: this file mixes layout compatibility and arithmetic diagnostics.
