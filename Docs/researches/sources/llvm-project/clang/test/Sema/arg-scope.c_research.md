# Research: sources/llvm-project/clang/test/Sema/arg-scope.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arg-scope.c`
Another positive parameter-scope test. `sizeof b` in `aa` and `A[i]` in `foo` confirm parameter names are in scope for subsequent declarators even outside the explicit C99 VLA case. Integration is parser/sema name lookup.
