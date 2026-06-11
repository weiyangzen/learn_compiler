# Research: sources/llvm-project/clang/test/Parser/builtin_source_location.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/builtin_source_location.c`
Purpose: verifies zero-argument builtin source-location functions `__builtin_LINE`, `COLUMN`, `FUNCTION`, and `FILE` parse only with empty argument lists. The malformed calls with `42` or `double` should all error identically. Integration role is builtin parser arity enforcement.
