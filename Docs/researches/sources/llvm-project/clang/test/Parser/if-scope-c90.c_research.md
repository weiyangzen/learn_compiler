# Research: sources/llvm-project/clang/test/Parser/if-scope-c90.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/if-scope-c90.c`
- Purpose: demonstrates C90 scope rules for enum constants declared in an `if` condition’s `sizeof(enum {...})`.
- Key details: returning `a` and `b` after the `if` is valid in C90, so `expected-no-diagnostics`.
- Integration/risk/study notes: paired with the C99 file to document standard-version scope changes.
