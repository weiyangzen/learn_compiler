# Research: sources/llvm-project/clang/test/Parser/builtin_classify_type.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/builtin_classify_type.c`
Purpose: acceptance and misuse tests for `__builtin_classify_type`. It checks direct-call syntax, rejects indirect calls via `(*__builtin_classify_type)(a)`, and uses the builtin in static array bounds and ordinary expressions. Integration role is builtin-call parsing restrictions.
