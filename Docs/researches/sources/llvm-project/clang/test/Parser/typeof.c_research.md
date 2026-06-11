# Research: sources/llvm-project/clang/test/Parser/typeof.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/typeof.c`
- Purpose: parser diagnostics for GNU `typeof` syntax and misuse.
- Key details: rejects combining `typeof` with other type specifiers improperly, malformed declarations like `short TInt eee`, illegal `void` arrays, broken `typeof(void ary[7])`, and accepts `typeof(TInt)` / `__typeof__(a)` usage. `const typeof (*pi)` is a particularly odd declaration form.
- Integration/risk/study notes: important for GNU-extension declarator grammar and recovery.
