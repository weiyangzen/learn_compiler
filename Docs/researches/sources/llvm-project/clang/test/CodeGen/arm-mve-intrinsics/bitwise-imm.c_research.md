# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/bitwise-imm.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/bitwise-imm.c`
Purpose: tests immediate-form MVE bitwise intrinsics `vbicq_n_*`, `vorrq_n_*`, and `vmvnq_n_*`, plus masked `_m` and `_x` variants and polymorphic overload spellings. The important IR pattern is constant canonicalization into splat masks combined with predicate materialization and either merge-select from the original/inactive value or select-from-`undef` for `_x`. Risk is immediate encoding/canonicalization drift and confusing masked-merge semantics with masked-undef semantics.
