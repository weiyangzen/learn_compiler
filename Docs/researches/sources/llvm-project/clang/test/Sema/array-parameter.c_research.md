# Research: sources/llvm-project/clang/test/Sema/array-parameter.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-parameter.c`
`-Warray-parameter` behavior for C. It checks when differing array bounds across declarations are considered mismatched, and when qualifiers like `const/static/restrict/volatile` or VLA `[*]` should suppress warnings. Integration is function type redeclaration diagnostics.
