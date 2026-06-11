# Research: sources/llvm-project/clang/test/CodeGen/pass-by-value-noalias.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pass-by-value-noalias.c`
Purpose: checks the effect of `-fpass-by-value-is-noalias` on IR parameter attributes for large-by-value aggregates on AArch64 iOS. Important symbol is `struct Foo` and function `take(struct Foo)`; the key dependency is ABI lowering deciding the struct is passed indirectly. Integration role: protects an optimization-facing contract (`noalias` on by-value indirect parameters); risk is target/ABI sensitivity if indirect passing rules change.
