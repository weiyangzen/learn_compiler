# Research: sources/llvm-project/clang/test/Sema/align-x86-64.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/align-x86-64.c`
Regression for aligned aggregate array element sizing on x86-64. `UINT192` is a 24-byte struct with `aligned(16)`, and initializing `ten2mk192M[]` is expected to fail with “size of array element”, while `sizeof` still reflects the padded total. Study note: this file documents a tricky interaction between explicit alignment and array element size rules.
