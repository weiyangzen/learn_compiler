# Research: sources/llvm-project/clang/test/Sema/PowerPC/ppc-dmf-types.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/ppc-dmf-types.c`
Purpose: enforces the restricted usage model for PPC MMA data-matrix types `__dmr1024` and `__dmr2048`. Important coverage includes illegal use as function params/returns, globals, struct fields, casts, scalar conditions, arithmetic, comparisons, and subscripts. Role: this is the core type-system fence around MMA-only opaque types; study note: pointers to the types are allowed in more places than values are.
