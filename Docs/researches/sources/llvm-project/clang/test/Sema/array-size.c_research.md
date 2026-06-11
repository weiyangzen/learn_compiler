# Research: sources/llvm-project/clang/test/Sema/array-size.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-size.c`
32-bit Darwin companion for array size limits. It shows the boundary around `1073741824` elements for `int` arrays, with `x4` just below the failing threshold. This is a pure implementation-limit regression.
