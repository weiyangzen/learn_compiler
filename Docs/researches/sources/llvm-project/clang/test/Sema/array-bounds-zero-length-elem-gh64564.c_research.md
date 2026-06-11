# Research: sources/llvm-project/clang/test/Sema/array-bounds-zero-length-elem-gh64564.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-bounds-zero-length-elem-gh64564.c`
Regression for huge indices into tentative zero-length arrays. `a[][0]` and `S s[]` trigger tentative-definition warnings, while later oversized indices must not crash Sema. Study note: this file is mostly about robustness around degenerate array types.
