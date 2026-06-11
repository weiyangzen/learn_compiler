# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize2.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize2.c`
- Purpose: validates normalized integer metadata not only on function definitions but on function-pointer parameters and indirect call sites.
- Important symbols/configuration: functions `foo`, `bar`, `baz`, and `uni`; same experimental normalization flag as above.
- Dependencies/integration: checks enclosing function `!type` metadata plus `llvm.type.test` against normalized encodings for function-pointer parameter types, including a transparent union case.
- Risks/study notes: complements the previous file by covering higher-order function signatures rather than simple direct definitions.
