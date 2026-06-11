# Research: sources/llvm-project/clang/test/Preprocessor/macro-reserved-ms.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro-reserved-ms.c`
Purpose: ensures Microsoft extensions relax a reservation rule that would otherwise warn on redefining `inline`. Important configuration is `-fms-extensions` plus `expected-no-diagnostics`. Integration role: asserts MS-compat mode accepts `#define inline _inline` / `#undef inline`. Risk/study note: this is narrowly scoped to one compatibility allowance, not a general reserved-macro test.
