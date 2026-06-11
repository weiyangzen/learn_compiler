# Research: sources/llvm-project/clang/test/CodeGen/exact-div-expr.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exact-div-expr.c`
Purpose: ensures pointer-difference-to-`long long` optimization lowers as arithmetic shift (`ashr`) instead of signed divide. `test` is tiny but ABI-relevant for pointer subtraction canonicalization.
