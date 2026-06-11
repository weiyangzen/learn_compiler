# Research: sources/llvm-project/clang/test/Sema/variadic-incomplete-arg-type.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/variadic-incomplete-arg-type.c`
- Purpose: rejects passing incomplete or `void` values as variadic arguments.
- Important symbols/configuration: `CFErrorRef` to incomplete `struct __CFError`; `junk(1, *error, (void)0);`.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: simple but important completeness check at call-site argument formation.
