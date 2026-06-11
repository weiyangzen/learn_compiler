# Research: sources/llvm-project/clang/test/Parser/offsetof.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/offsetof.c`
- Purpose: parser recovery for malformed `__builtin_offsetof` member designators.
- Key details: missing `)` after `x` and invalid `x->b` designator both produce matching-paren diagnostics.
- Integration/risk/study notes: narrow builtin-syntax test.
