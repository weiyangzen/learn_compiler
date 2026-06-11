# Research: sources/llvm-project/clang/test/CodeGen/pointer-arithmetic-align.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pointer-arithmetic-align.c`
Purpose: checks that constant-offset pointer arithmetic into a struct field preserves derived alignment in emitted stores, while variable offsets degrade alignment to 1. Important symbol is `struct a` with `uint64_t b` and `block[16]`, plus functions `ptradd_*`, `ptrsub_4`, and `neg_ptradd_var_index`; dependencies are `-O1`, GEP folding, and TBAA metadata. Integration role: this protects alias/alignment reasoning in CodeGen before optimization; risk is brittleness to optimizer canonicalization of GEPs and attributes like `initializes`.
