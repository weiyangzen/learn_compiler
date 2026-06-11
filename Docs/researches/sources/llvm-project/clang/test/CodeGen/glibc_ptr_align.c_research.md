# Research: sources/llvm-project/clang/test/CodeGen/glibc_ptr_align.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/glibc_ptr_align.c`
Purpose: checks that pointer-alignment idioms modeled on glibc do not get `inbounds` GEP when the computed base may be constant null, but do when the null-vs-base choice is runtime-dependent. Symbols are `glibc_ptr_align`, `glibc_ptr_align_commuted`, and `glibc_ptr_align_non_constexpr`. Dependencies are pointer arithmetic canonicalization, constant folding of `sizeof(long) < sizeof(void*)`, and `inbounds` safety rules. Integration role is optimizer-safety oriented; risk is incorrectly promising provenance/UB properties via `inbounds`.
