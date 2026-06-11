# Research: sources/llvm-project/clang/test/Sema/warn-memset-bad-sizeof.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-memset-bad-sizeof.c`
Minimal no-diagnostic regression for `memset(dstptr, 0, sizeof(s))` where `dstptr` is an `__auto_type` alias to `&s`. Purpose is to ensure the “bad sizeof” heuristic does not misfire through `__auto_type`. Integration-wise it protects analyzer precision for destination-size matching.
