# Research: sources/llvm-project/clang/test/Sema/arg-duplicate.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arg-duplicate.c`
Old-style function definition diagnostic test. `f3` intentionally duplicates parameter names in both identifier list and declarator declarations, and `f4` checks a follow-on too-many-arguments warning when calling it. Integration is with legacy K&R parameter parsing and redeclaration diagnostics.
